# Welcome to the x-effect wiki!
## Product Requirements
Main Feature - Users will track “the x effect” for a desired goal - say for example, they want to quit smoking - the app will let them mark an “X” for each day they don’t smoke.
We will need to store a calendar for each “goal” that each user has, and each day in the calendar will need a boolean (“X” or “No X”) 

## The Minimum Requirements For This - 
## 	Back End (Node? Express? Mongo?)
* DB Storage 
    * A user model
        * username/google/facebook auth
        * Email
        * Password
        * Associated “x calendar” array (array of _ids?)
    * An “X Calendar” model
        * A title
        * A description - motivation, length of goal
        * An ongoing array of dates (user defined beginning, indefinite ending?)
        * Each date needs a boolean (“X” or “no X”)
    * Authentication (for aforementioned user model)
	
## Front End (React?)
* A landing/login/signup page
* An overview page (calendar view)
    * This could allow users to go back and check days that they forgot to check, but kept their goal going
* A stats page - longest streak, percentage of days goal met
* A countdown - days left until goal met (say you wanted to go 30 days without a soda or something, it could countdown the days etc.)
* A daily view



We could do this super minimalist. When you log in you are simply presented with a list of your current “x” goals and are prompted to X or not X each one
We could handle this like a simple check-in 



