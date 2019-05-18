Welcome to the ECE387-Final wiki!

This project is to build a step counter. Currently, the application of step counter is covered in a lot of devices, such as mobiles, watches. The reason is, it is convenience for users to scale their exercise effort.Thus, I want to understand how the step counter works and create an own step counter.

The idea is, using a small arduino module which can be attached on a bracelet to sense user's steps and calculate the calories burn and moving distance. Also, the detected steps should be able to show on the mobile so that the users can easily see their calories burn and the distance they move.

To get this goal, two devices must be used. One is a Bluetooth module HC-05 and another is Accelerometer sensor ADXL335.
The arduino module I choose is Lily pad, since it is small enough to carry.

On the mobile part, the application I used is ardutooth. The detected data will automatic display on the app after transferring. When download the app, user need to set the name of the each rows.
(https://play.google.com/store/apps/details?id=com.frederikhauke.ArduTooth&hl=en)
![](https://github.com/xur6/ECE387-Final/blob/master/WeChat%20Image_20190517195507.jpg)
(I don't understand why it automatically rotate my image and I don't know how to modify it)

On the arduino part, three module will be discussed.
Firstly, about the Lily pad, before connecting each module to the Lily pad, uploading the arduino code to the Lily pad through a arduino uno. Before uploading code, it is important to remove the chip on the arduino uno or it will not allow to upload code to Lily pad. For the calculation of calories burn, different weight and height may cause different calorie consumption. I used a model which is similar with myself, which is 49 calories burn per 1000 steps and I assumed the unit step length as half meter. (https://www.verywellfit.com/pedometer-steps-to-calories-converter-3882595).

Secondly, the bluetooth module should connect to the pin 10 and pin 11 of the Lily pad instead of regular rx and tx pin. Thus, we can use function SoftWareSerial to transfer data to mobile.

Thirdly, the Accelerometer sensor does the snesing in 3 dimensions for the acceleration. There are 3 analog pins, x, y, z to submit data and can be seem as a coordinate with three axis. Normally, we just use 2 pins, x and y. x performs in backwards and forwards direction and y performs in upwards and downwards directions. When user's hand waves forward or backward,  the height of hand also changes. Normally, the detected value should around 512 which means the user stay in the position or doesn't wave his hand. When the detected value is lower than 512, that means the sensor is moving backward or downward, otherwise moving forward or upward. Thus, we can set two threshold values for the cases of moving forward/upward and moving backward/downward on both x direction and y direction such that when the user wave his hand over a certain angle, one step will be counted. The range I set is from 490 to 530, if the detected value is in this range, we assume the user stays in the position.

![](https://github.com/xur6/ECE387-Final/blob/master/WeChat%20Image_20190517192610.jpg)

As the image shows above, both Bluetooth module and Accelerometer sensor need to connect voltage input and ground pin. Also, since the acceptable voltage of Accelerometer sensor must be lower than 3.3V, we must use a 3.3V battery as power supply of the Lily pad. In my video, I use the arduino uno as a power supply for substitution. By my test, all the wires and modules can hide under the Lily pad and stick on the bracelet. But, in order to show more details, I didn't do that in the video and I explored the Bluetooth and Accelerometer sensor.

During this project, I spent a lot of time on code uploading. I didn't know it is necessary remove the chip on arduino uno or it could not upload the data to Lily pad. Also, through I was trying to upload the code to Lily pad, the uploading board still need to be arduino uno since the the code uploads through uno. That is an interesting part in my project.

For improvement, I will try to build a more complex mobile app which is allow the user to input their personal information such as height and weight. So, the calorie burn will become more accurate. 
