
<h2> What is Fitness Rivals?


Fitness Rivals is your ultimate fitness companion, offering a comprehensive platform to elevate your workout experience. With a diverse array of exercises tailored to your preferences and goals, staying motivated has never been easier. Engage with a supportive community by posting messages on the feed and adding friends to your workout circle for added accountability and encouragement. Keep tabs on your daily activity with step tracking features, ensuring you stay on top of your fitness game. And for those who thrive on competition, track your progress on the leaderboard to see where you stand among your peers. Get ready to crush your fitness goals and reign supreme with Fitness Rivals.

<h2> What is Fitness Rivals for?

Fitness Rivals aims to provide a fun workout experience and also fosters a sense of community and camaraderie among its users. Through the app, individuals can connect with friends, family, or even fellow fitness enthusiasts to embark on their fitness journey together. The incorporation of a social feed allows users to share their progress, achievements, and motivational messages, thereby fostering a supportive environment conducive to sustained fitness endeavors. The app's interactive features encourage friendly competition among peers, further motivating users to stay active and engaged.

Additionally, Fitness Rivals places a strong emphasis on accountability and progress tracking. Users can monitor their daily steps, and workout frequency, enabling them to gain valuable insights into their overall fitness regimen. The app's intuitive interface provides users with comprehensive analytics and performance metrics, empowering them to make informed decisions about their health and wellness. Furthermore, the incorporation of a leaderboard feature allows users to compare their progress with friends and track their ranking, adding an element of fun and excitement to their fitness journey. Ultimately, Fitness Rivals transcends the traditional boundaries of a fitness app by not only providing users with the tools they need to achieve their fitness goals but also fostering a sense of community, motivation, and accountability every step of the way.

<h2> What problem does Fitness Rivals solve?

An app like Fitness Rivals addresses several common challenges that individuals often encounter on their fitness journey. Firstly, it tackles the issue of lack of motivation and accountability. Many people struggle to maintain consistency in their workouts and stay motivated over time. By incorporating social features such as friend connections, and leaderboards, Fitness Rivals creates a supportive environment where users can draw inspiration from their peers, engage in friendly competition, and hold each other accountable, thereby increasing adherence to their fitness routines.

Secondly, Fitness Rivals helps users overcome the obstacle of limited variety and guidance in their workouts. Without access to diverse exercise routines or professional guidance, individuals may become bored with their workouts or struggle to achieve their desired results. Fitness Rivals offers users a wide range of exercises tailored to their goals and fitness levels, ensuring they stay engaged and challenged throughout their fitness journey.

Furthermore, Fitness Rivals addresses the challenge of tracking progress and staying informed about one's fitness metrics. Without a systematic way to monitor their activity levels, users may find it difficult to gauge their progress accurately or identify areas for improvement. Fitness Rivals empowers users to track their steps, calories burned, workout frequency, and more, providing valuable insights into their fitness regimen and enabling them to make informed decisions to optimize their health and wellness outcomes.

In summary, Fitness Rivals serves as a comprehensive solution to the common barriers that individuals face when striving to maintain a consistent fitness routine and achieve their wellness goals. By fostering a supportive community, providing diverse workout options, and offering robust progress tracking tools, the app empowers users to overcome obstacles, stay motivated, and make tangible progress on their fitness journey.

## UI Design Specifications




1. Logo for the app is attached here:  [Fitness Rivals Official Logo](https://github.com/yash7210/CSC305_Team16/assets/85038009/e0d51265-adbd-4cc9-b53a-88008daa228b). Please use this logo for further development or attach newer versions here for documentation. 

2. The Fitness Rivals official App Icon is: [Fitness Rivals Official App Icon](https://github.com/yash7210/CSC305_Team16/assets/85038009/a2828280-7a09-4402-b14b-48248487c9d3)


2. The hex color scheme for the screens are: 

   - Welcome Screen, Login Screen, Signup Screen - #81FEC9 (light green), #14D5B0 (darker green)

   - Profile Screen, User Feed, Workout Screen 1, Workout Screen 2, NPS, Friend Screen - #70F7BB (green), #FFFFFF(white)

3. The Google login and Signup Buttons need to follow specifications mentioned in [Google Branding Guidelines](https://developers.google.com/identity/branding-guidelines)

## Frontend and Backend Design Schema
![Frontend Backend Diagram FitnessRivals Wiki](https://github.com/yash7210/CSC305_Team16/assets/123680749/4f157cf1-38cc-4da9-bba2-920b337faa65)

**Frontend:**
The frontend of Fitness Rivals is where the user interacts with the app. This includes actions like logging in or signing up, providing their personal metrics (such as height, weight, and age) to create their profile, viewing a leaderboard of other user stats, viewing a social feed where users can post their accomplishments, a friend list, adding their step count form Google Fit to their profile, view their own profile, set a profile picture, and selecting workouts they want to do via the Excercises API. The frontend sends requests to the backend for authentication and to fetch or update user data that is stored in the Firebase Real-Time Database.

**Backend:**
Fitness Rivals utilizes Google Firebase for its backend infrastructure. Google Firebase does NOT handle user authentication, as this is handled by signing into the app with a Google account, which leverages Google Authentication. It also serves as the primary database where user profiles, including user metrics, profile picture, step count, and completed workouts, are stored. Also stored are the View Counts for all pages on the app for analyzing which screens are being used the most. Firebase provides real-time syncing, allowing for seamless data updates across devices. Firebase tracks the users chosen rating of how likely the user will recommend the app to their friends.

**External Services:**
In addition to Firebase, Fitness Rivals integrates with external services to enhance its functionality. The app fetches workout data from an external Workout API, allowing users to browse and select from a variety of workout options. Integration with Google Fitness enables Fitness Rivals to track users' step counts, providing additional metrics for their fitness goals. This architecture ensures a seamless user experience, with secure authentication, robust data storage, and access to external services for diverse workout options and fitness tracking capabilities.

## API for Workout Display
<img width="7797" alt="Welcome to FigJam (3)" src="https://github.com/yash7210/CSC305_Team16/assets/85038009/3e802945-fee0-4cdb-9f47-97d9872c6705">


The workout API was setup using API Ninjas, further documentation on how to use the API can be found here: [API Ninjas Exercise API](https://api-ninjas.com/api/exercises). 

The steps to setup and use this API are detailed below:
1. Create an account with API Ninjas 
2. Get the API key 
3. Set the API key in the "Header" section of Thunkable's API setup. Also set the URL to https://api.api-ninjas.com/v1/exercises?muscle=
4. Write the appropriate code to display all the muscle groups and call the respective GET request to receive the exercises for the muscle group in JSON format.  

Currently the Thunkable blocks are used to store the exercises in a list and convert them to objects that can be displayed on Workout Screen 2. On Workout Screen 2 an exercise can be selected to get further information on the type, equipment, difficulty and instructions. This is done by sending out another GET request similar to the above steps but simply displaying different properties of the JSON object. 
Example: if the user selects abdominals, the URl 

## API for Google Steps Tracking 

Guidelines for how to setup the Google Fit API for Android Devices is detailed on the following site: [Google Fit Android](https://developers.google.com/fit/android/get-started). In order for this API to work correctly the user must have both the Fitness Rivals App and the Google Fit App installed on their phone. The exact day from which the step count should begin can also be set by the developer. 

## Backend Schema

**Wiki: Backend Schema**

When a user signs up for Fitness Rivals using Google, they are assigned a UserID. This UserId, ex. 12345, is used as the name of the object that will store the user's data, which is stored as properties of that UserID object,  and all to be found within the real-time database in Google Firebase. The data found in these properties are **age, heightft, heightin, name, steps, weight, ctr, promoter score, feed, and friends**. The feed and friends properties are the **only** properties under the UserID object that are themselves an object, because the feed and friend object properties store the user's posts and friends as properties under the feed and friends objects. A table will be provided below to help clarify the relationship of the properties found within the UserId object.

**UserId: 12345**

| Property       | Value                                            |
|----------------|--------------------------------------------------|
| age            | "21"                                             |
| heightft       | "6"                                              |
| heightin       | "0"                                              |
| name           | "Steven"                                         |
| steps          | 0                                                |
| weight         | "150"                                            |
| ctr            | 0.05                                             |
| promoter score | 8                                                |
| feed           |                                                  |
|                | post1: "Hello"                                   |
|                | post2: "Just ran"                                |
|                | post3: "Feeling great after the run!"            |
|                | post4: "Time for a post-run snack"               |
| friends        |                                                  |
|                | friend1: "Alice"                                 |
|                | friend2: "Bob"                                   |
|                | friend3: "Charlie"                               |
|                | friend4: "David"                                 |


**Confused by Additional Properties in the UserId Object?**

This portion of the Wiki, authored on 4/16/24, may not share the same properties or the same order of properties as present within the table above. This, however, does not alter the logic being applied. All user data will always be stored as properties under the UserId object found in the RTDB, and if the property needs to store multiple values, such as feed or friends, then the property is created as an object.


## Fitness Rival Screens and Code Blocks Explanation 

### 1. Login 
<img width="1058" alt="Welcome to FigJam (4)" src="https://github.com/yash7210/CSC305_Team16/assets/85038009/344b24fe-d9f5-4e70-a081-ecdd39346641">

**Analysis:**

- **App Variables** for email, password, and userId is initialized. Once signed in, these app variables will store the user's info for these logic credentials.

- **Screen View Metric** is a cloud variable that is added by 1 for login screen views.

- **Google Login API** is then called. If error is returned it will be displayed on the error label. If a proper response is provided, then the app variables for userID and email are set to the appropriate response blocks. Once complete the user is navigated to the profile screen.

### 2. Signup 

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/92bee38f-d976-458a-8bb6-cea53a71046a)
![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/6a26c8c3-bdfe-40c9-85b5-8ecb26be5c92)

**Analysis:**

- Increments signupScreenViews as a metric.

- Google_signup function is called when google button is pressed. The function calls the Google API, returning an error if error is returned from API or if successful, sets userID and email to those returned by the API.

### 3. Profile 

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/77cff215-bb5d-40b5-a50a-7454fc3c3c8a)

**Code Block #1:**

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/c0212947-c23d-4b0d-a582-2a5683d235c7)

**Analysis #1:**

- if current user does not have any properties under their userID, the userID is implemented into the RTDB as a cloud variable with properties listed in the object, like image, name, and feed.

- if user does have properties under their userID in the RTDB, then their picture, name, age, and rest of their properties are set to the profile screen UI where those values are required to go. Age and name go to the age and name label for example. profile click-through rate is then incremented by 1 for our analytics.

**Code Block #2:**

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/fd48c710-183f-4704-9338-0d7557a44fde)

**Analysis #2:**

- additional buttons at the bottom of the profile screen simply **navigate** to their respective screens.

### 4. Profile Edit 

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/50fcac89-fa3a-45fa-b9c4-eca45de4eb79)

**Code Block #1:**

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/e9f96494-891b-495a-ae6a-de7006e7ce71)

**Analysis #1:**

- If userID has no properties, set all user metrics to null. If userID does have properties, set those properties to the values located in the RTDB.

**Code Block #2:**

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/7d6dff6d-0daf-4a0d-b8b5-bfde293c242f)

**Analysis #2:**

- if any of the inputs are empty, the error label is set to remind the users that all fields must be filled. If the inputs are not empty, then the values in the RTDB are set to the inputs provided by the user, and the user is navigated back to the profile after the CTR is incremented.


**Code Block #3:**

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/7976a9a7-0b6f-41df-a818-407204ce678c)

**Analysis #3:**

- if the user did provide a photo from the library and an error was provided, the error label is set to that error. if the user did provide a photo and it was successful, then their image in the RTDB is set to the file of that image.


### 5. Leaderboard 
### 6. User Feed
### 7. Friend Feed
### 8. Workout 1 
### 9. Workout 2
### 10. Friends 
### 11. Net Promoter Screen

## Cloud Functions

### storeString(function for feed functionality) part 1

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/7610db3d-c690-4ba8-bf24-84cb2258faa8)

1. First, the Firebase functions and SDK are employed to allow communication into the RTDB, followed by the implementation of Cross-Origin Resource Sharing(CORS), allowing for a user to call the HTTP request and receive information from another origin(our Firebase RTDB).

2. The function is then initialized, with all of its contents wrapped within cors to allow for the requests to be properly managed. After a console log for debugging reasons, a **try-catch** is used. If the request body is a string, it will be parsed into JSON, otherwise, a 400 error occurs while returning the improper body.

3. The userId and inputString are then extracted from the body, and if the userId is not provided, the 400 error is sent with the improper body.

4. If no errors occur, the program gets the user feed with the appropriate userID.

#### storeString part 2

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/c15fbc67-9a3b-40b8-a0f4-a84dcb0fb75a)

1. If the inputString was not provided, then the request was made to fill out the user's feed, or a feed of their friend. An if statement catches this logic and follows inside if inputString is not found.

2. return userFeedRef is part of the Firebase RTDB API that reads data from the user feed. After that, the "then" line links a chain to the return, allowing the function to continue.

3. once continued, updatedFeed is given the feed data with a snapshot, and feedArray is the conversion of the updatedFeed object into an array.

4. lastly, CORS is used again to allow the response to be shared with any origin, and then "res. status(200).json(feedArray) sends the HTTP response. The program is then closed as the chain off the return statement has been ended.

#### storeString part 3

![image](https://github.com/yash7210/CSC305_Team16/assets/90434593/04ff480d-8df4-41ff-8ce7-0f6a6443c117)

1. If an inputString **was provided**, we arrive here. Once again, the current feed data is called and we fall into a then chain. 

2. Within the first chain, we set the const feed with a snapshot to receive the current feed data, extract the postnumbers from the feed keys(each post is labeled post1, post2, ...., postN), find the maximum post number of the keys received, and then generate the new post key by adding the "post" string to an integer one higher than the max post number.

3. A new child is handed to the feed parent with the new post key and the inputString from the request body. This is where the Firebase RTDB has the string being stored.

4. lastly, we fall into another then chain, where we follow the same procedure as if an input string was not provided. We get the current feed with the new input string and return it as an array.

