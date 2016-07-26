Welcome to the personTracking wiki!

# Use cases of person tracking with SDK1
useful person tracking wiki:  
https://wiki.ith.intel.com/display/rspersontracking/Person+Tracking+Features  
code:
https://github.intel.com/Realsense/PersonTracking  


The SDK Person Tracking algorithm tracks the body movement of a person in front of the camera, and provides the following set of information:  
* Skeleton Joints: Retrieve the position of joints (and bones) that can be used to animate the body movement.
* Body Movement: Tell where the body is in the camera field of view. 
* Face Recognition: Perform face recognition against a database of registered users.
* Gesture Recognition: Recognize certain body/hand gestures.
* Expression Detection: Detect a set of facial expressions.

The Person Tracking algorithm works with camera model R200 and SR300 only and is in the Preview quality.

## 1. Skeleton joints
Query the skeleton joints of body.
### 1.1 could configure which area to track  
https://software.intel.com/sites/landingpage/realsense/camera-sdk/v1.1/documentation/html/index.html?skeletonmode_skeletonjointsconfiguration_pxcpersontrackingconfiguration.html
 
**AREA_UPPER_BODY**  
Track all joints in the upper body.  
  
**AREA_UPPER_BODY_ROUGH**  
Track four points in the upper body: head, left and right hands, and chest.  
  
**AREA_FULL_BODY**  
Reserved; Track all joints in the full body.    
  
**AREA_FULL_BODY_ROUGH**   
Reserved; Track four points in the full body: head, left and right hands, and chest.   
  
For each joint, it has a type:  
https://software.intel.com/sites/landingpage/realsense/camera-sdk/v1.1/documentation/html/index.html?jointtype_personjoints_pxcpersontrackingdata.html   

* JOINT_HEAD
* JOINT_NECK
* JOINT_SHOULDER_LEFT        
* JOINT_SHOULDER_RIGHT
* JOINT_SPINE_BASE
* JOINT_SPINE_MID
* JOINT_SPINE_SHOULDER
* JOINT_HIP_LEFT                        
* JOINT_HIP_RIGHT
* JOINT_WRIST_LEFT
* JOINT_WRIST_RIGHT
* JOINT_ELBOW_LEFT        
* JOINT_ELBOW_RIGHT
* JOINT_HAND_LEFT                        
* JOINT_HAND_RIGHT                        
* JOINT_HAND_TIP_LEFT
* JOINT_HAND_TIP_RIGHT
* JOINT_THUMB_LEFT        
* JOINT_THUMB_RIGHT
* JOINT_KNEE_LEFT                
* JOINT_KNEE_RIGHT
* JOINT_ANKLE_LEFT
* JOINT_ANKLE_RIGHT
* JOINT_FOOT_LEFT
* JOINT_FOOT_RIGHT

### 1.2 can also configure maxed tracked person for skeleton joint tracking
### 1.3 each tracked joint point
    
    struct SkeletonPoint {
        JointType     jointType;
        pxcI32        confidenceImage;
        pxcI32        confidenceWorld;
        PXCPoint3DF32 world; //camera coordinate
        PXCPointF32   image;//color image coordinate
    };
    
### 1.4 image coordinate, world coordinate  
https://software.intel.com/sites/landingpage/realsense/camera-sdk/v1.1/documentation/html/index.html?doc_essential_coordinate_systems.html  

**image coordinate:**  
topleft (0,0), x ranges from 0 to width-1, unit is pixel, y ranges from 0 to height -1.  

**camera coordinate/world coordinate:**  
https://software.intel.com/sites/landingpage/realsense/camera-sdk/v1.1/documentation/html/index.html?doc_essential_coordinate_systems.html  

For rear facing cameras (the cameras face towards the scene), the default camera coordinate system is the **right handed system** as the X axis pointing to the right of the user, the Y axis up and the Z axis towards the user. The reference does not change with the camera mirror mode. The camera coordinates values are in meters, if not explicitly specified.  
Note: the origin(0,0,0) is at the center of the depth camera. Unit is in meters.  

Depth, color, camera/world coordinate are different, use projection interface to transform between them. The color and depth image coordinate system is:   
https://software.intel.com/sites/landingpage/realsense/camera-sdk/v1.1/documentation/html/index.html?member_functions_pxcprojection.html  

## 2. body movement
can track a specific person.  
Can detect: segmentation, 3d blob image(3d mask image), head pose, orientation,  2d bounding box,  unique id, center of mass.  
 
### 2.1 segmentation data:
**2d mask**  
PXCImage, could get ImageData and associated data buf inside it.  
The 2D segmentation image mask of the tracked person. The pixel value is 255 for foreground object (the tracked person) and 0 for background.  

**3d blob image**  
The 3D image mask of the tracked person. The pixel value is 255 for foreground object (the tracked person) and 0 for background.  
Result is also PXCImage.  
### 2.2 headpos
    struct PoseEulerAngles {
        pxcF32 yaw; //rotate based on the uper vector
        pxcF32 pitch; //rotate based on the side to side vector
        pxcF32 roll; //rotate based on the front vector
    };  

**question: what’s the coordinate of the 3 angles?**  
roll, pitch, yaw, is counter clockwise rotation based on x, y ,z.  
**question:As in orientation , facing the camera is treated as front, is the x facing the camera?**  
can be verified according to actual result.  

### 2.3 orientation

    struct OrientationInfo {
        PersonOrientation orientation;
        pxcI32 confidence;
    };  

the direction of facing the camera is treated as front.  

**ORIENTATION_FRONTAL**  
The person is shown a frontal orientation.  
  
**ORIENTATION_45_DEGREE_RIGHT**  
The person is 45 degree turning to the right.  
  
**ORIENTATION_45_DEGREE_LEFT**  
The person is 45 degree turning to the left.  
  
**ORIENTATION_PROFILE_RIGHT**  
The person is about 90 degree turning to the right.  
  
**ORIENTATION_PROFILE_LEFT**  
The person is about 90 degree turning to the left.  
  
**ORIENTATION_REAR**  
The person is showing his/her back.  
  
### 2.4 Bounding box data:

    struct BoundingBox2D {
        PXCRectI32 rect; //color image pixel based。
        pxcI32     confidence;
    };

### 2.5 mass center
 
    struct PointCombined {
        PointInfo image;
        PointInfo world;
    };
 
### 2.6 user id
The unique identifier of the tracked person.   
This id seems automatically assigned to every tracked person.  
**Question: What’s the difference of this id and the id in face recognition？**  
they are different ID, each tracked person has an ID, the registered person has an ID in database.

## 3. Face recognition

There is a database to store the registered person.  
The database can be exported/imported, so can be switched.  
Could check whether a person is in the recognition database.  
Could get the id of the registered person.  
Can register/unregister a person.   
As sdk said can register multiple poses of a person into the databse, so I guess the same person can be registered multiple times. And the regicognition module would treat different poses correctly.  
Registered person got a id in the database.  

## 4. Gesture recognition
Only support **point gesture**.  
Can check whether a person is perform pointing gesture.  
Can get following pointing info:

    struct PointingInfo {
        PointingData3D worldPointingData;
        PointingData2D colorPointingData;
        pxcI64 gestureStartTimeStamp;
        pxcI32 confidence;
    };
 
## 5. expression detection
Can get the expression of a person with its confidence.  
Supported expressions:  

**NEUTRAL**  
The person does exhibit any tenderness of expression.  
  
**HAPPINESS**  
The person is happy.  
  
**SADNESS**  
The person is sad.  
  
**SURPRISE**  
The person is surprised.  
  
**FEAR**  
The person is afraid of something.  
  
**ANGER**  
The person is angry.  
  
**DISGUST**  
The person is disgust against something.  
  
**CONTEMPT**  
The person is contempt from something.  
  
The confidence of each expression:  

    struct PersonExpressionsResult {
        pxcI32 confidence;
    };  
