# CS3354-Group9-Sprinkler
Zachary Sherrell
Michael Cat
Joshua Borgueta
Cole Franks
Paul Peters
Diep Tran

## Running the App

How to Use:

Download The Zip File and Extract it

Go to Project Branch in Command Prompt

cd Downloads
cd "CS3354-Group9-Sprinkler (1)"
cd "CS3354-Group9-Sprinkler (1)"

Command Prompt: 

set CF_API_TOKEN=cfut_hvMYId74Gwx5Nf5H53u0ANCWEofAIqgIArSYCQ3q65242b70 (Real token is in comments of the submission)

cd frontend

python app.py

Then go to your browser and input this URL:
http://127.0.0.1:5000/login

To Verify Database go to:
http://127.0.0.1:5000/db_browser


## Testing and Deployment

AquaThink uses unit testing and integration testing to verify the functionality of individual software components and their interaction with the complete application.

### Test Environment

- Python 3
- Local web browser
- Internet connection for external API services
- Cloudflare D1 database
- Open-Meteo Weather API
- AquaThink frontend and backend modules

### Running the Application for Testing

1. Download or clone the GitHub repository.
2. Open Command Prompt in the main project directory.
3. Configure the Cloudflare API token using the credentials provided separately for grading.
4. Navigate to the frontend directory:

       cd frontend

5. Start the application:

       python app.py

6. Open a web browser and navigate to:

       http://127.0.0.1:5000/login

7. Create a test account or log in with an existing test account.
8. Follow the test case instructions below.

## Manual Test Cases

### T01 - Manual Activate Sprinkler

- Steps: Log in to AquaThink, locate the sprinkler control on the dashboard, and manually toggle the sprinkler ON and OFF.
- Input: Manual ON and OFF commands.
- Expected Result: The sprinkler status changes according to the selected command.
- Actual Result: Sprinkler control interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T02 - Auto Activate Sprinkler

- Steps: Locate the sprinkler control on the dashboard and enable automatic mode.
- Input: Automatic mode enabled.
- Expected Result: The sprinkler enters automatic mode and uses the application logic to determine watering activity.
- Actual Result: Automatic mode interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T03 - Change Color

- Steps: Open the user interface customization settings, select a different color, and save the changes.
- Input: New interface color.
- Expected Result: The application displays the selected color.
- Actual Result: Different interface colors are shown in the demonstration.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T04 - Change Display

- Steps: Open the display customization settings, modify the dashboard layout, and save the changes.
- Input: New dashboard display configuration.
- Expected Result: The dashboard displays the selected configuration.
- Actual Result: Display customization demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T05 - Add Preferred Time

- Steps: Open the watering schedule settings, select a preferred watering time, and save the settings.
- Input: A valid watering time.
- Expected Result: The selected watering time is saved and displayed.
- Actual Result: Watering schedule interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T06 - Add Preferred Day

- Steps: Open the watering schedule settings, select the preferred watering days, and save the settings.
- Input: One or more days of the week.
- Expected Result: The selected watering days are saved and displayed in the schedule.
- Actual Result: Watering schedule interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T07 - Connect Sprinkler

- Steps: Open the sprinkler settings and attempt to connect a new sprinkler system.
- Input: Sprinkler connection information.
- Expected Result: The application successfully connects to a physical sprinkler system.
- Actual Result: No physical sprinkler was available for connection. A placeholder was used instead.
- Status: FAIL.

### T08 - Change Sprinkler

- Steps: Open the sprinkler settings, modify the existing sprinkler configuration, and save the changes.
- Input: Updated sprinkler information.
- Expected Result: The application saves the updated sprinkler configuration.
- Actual Result: Sprinkler functionality demonstrated using the available application interface.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T09 - Create Account

- Steps: Open the registration page, enter valid account information, and submit the registration form.
- Input: Valid registration information.
- Expected Result: A new user account is created successfully.
- Actual Result: Account registration interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T10 - Login

- Steps: Open the login page, enter valid account credentials, and select Login.
- Input: Valid account credentials.
- Expected Result: The user is authenticated and redirected to the application dashboard.
- Actual Result: Login interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T11 - Logout

- Steps: Log in, open the user profile, and select Logout.
- Input: Logout command.
- Expected Result: The current user session ends and the user returns to the login page.
- Actual Result: Logout functionality presented through the profile interface.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T12 - Add/Remove User (Delete Account)

- Steps: Create or log in to a disposable test account, open the account settings, and select the account deletion option.
- Input: Account deletion request.
- Expected Result: The selected test account is removed from the system.
- Actual Result: Account deletion functionality presented in the demonstration.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T13 - Location Coordinates

- Steps: Open the property location settings, enter a valid location, and submit the information.
- Example Input: Dallas, Texas, United States.
- Expected Result: The application converts the location into geographic latitude and longitude coordinates.
- Actual Result: Property location interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T14 - Location Validation

- Steps: Open the location settings, enter valid property location information, and save the location.
- Example Input: Dallas, Texas, United States.
- Expected Result: The application validates and accepts the location.
- Actual Result: Location validation interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T15 - Request Water Advice

- Steps: Save a valid property location, return to the dashboard, and view the Weather and Watering section.
- Input: Valid property location and available weather information.
- Expected Result: The application provides a watering recommendation based on soil moisture, forecast precipitation, and rain probability.
- Actual Result: Weather information and watering recommendation interface demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T16 - Set Notification Time

- Steps: Open the notification settings, select a notification time, and save the changes.
- Example Input: 8:00 AM.
- Expected Result: The selected notification time is saved.
- Actual Result: Notification-related interface presented in the demonstration.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T17 - Select Preferred Notifications

- Steps: Open the notification settings, select the preferred notification options, and save the changes.
- Input: User-selected notification preferences.
- Expected Result: The application saves the selected notification preferences.
- Actual Result: Notification-related interface presented in the demonstration.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T18 - Modify User Permissions

- Steps: Attempt to locate and modify user account permissions.
- Input: Request to change user permissions.
- Expected Result: The application allows authorized users to modify account permissions.
- Actual Result: Account permission functionality was not implemented.
- Status: FAIL.

### T19 - Future Forecast

- Steps: Save a valid property location, open the dashboard, and view the weather forecast.
- Example Input: Dallas, Texas, United States.
- Expected Result: The application retrieves and displays future weather forecast information for the selected location.
- Actual Result: Weather and forecast functionality demonstrated.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T20 - Invalid Location

- Steps: Open the location settings, enter an invalid or nonexistent location, and attempt to save it.
- Example Input: An invalid city name such as InvalidCity123.
- Expected Result: The application rejects the invalid location and displays an appropriate error message.
- Actual Result: Invalid location test presented in the demonstration.
- Status: Demonstrated; final Pass/Fail confirmation required.

### T21 - Account Security

- Steps: Attempt to log in using invalid credentials and review access restrictions using a test account.
- Input: Invalid credentials and unauthorized access attempts.
- Expected Result: Unauthorized users are prevented from accessing protected account information and database resources.
- Actual Result: The database was exposed for project submission grading, resulting in a security limitation.
- Status: PARTIAL FAIL.

### T22 - Redirection Speed

- Steps: Open the login page, enter valid credentials, select Login, and observe the time required to load the dashboard.
- Input: Valid login credentials.
- Expected Result: The application redirects the user to the dashboard without unnecessary delay.
- Actual Result: Login and redirection test presented in the demonstration. No numerical timing measurement was recorded in the presentation.
- Status: Demonstrated; final Pass/Fail confirmation required.

## Automated Test Scripts

The following test scripts are available in the testing directory:

- [Weather Service Tests](testing/test_weather.py)
- [Sprinkler Service Tests](testing/test_sprinkler_service.py)
- [Watering Advisor Tests](testing/test_watering_advisor.py)
- [Watering Schedule Tests](testing/test_watering_schedule.py)
- [Preferred Notification Tests](testing/Select%20Prefer%20Notifications.py)
- [Notification Time Tests](testing/Set%20Notification%20Time.py)

### Executing the Test Scripts

Open Command Prompt in the main project directory.

The following commands can be used to attempt execution of the individual test scripts.

Weather Service:

    python -m unittest discover -s testing -p "test_weather.py" -v

Sprinkler Service:

    python -m unittest discover -s testing -p "test_sprinkler_service.py" -v

Watering Advisor:

    python -m unittest discover -s testing -p "test_watering_advisor.py" -v

Watering Schedule:

    python -m unittest discover -s testing -p "test_watering_schedule.py" -v

Preferred Notifications:

    python "testing/Select Prefer Notifications.py"

Notification Time:

    python "testing/Set Notification Time.py"

To attempt execution of the test modules following the test_*.py naming convention:

    python -m unittest discover -s testing -p "test_*.py" -v

The two notification scripts are executed separately because their filenames do not follow the test_*.py naming convention.

### Automated Testing Notes

The weather service tests use mocked API responses to test location retrieval, blank city input, and weather data formatting without requiring live API requests.

During final documentation, the weather test encountered a ModuleNotFoundError because the test script references the previous backend module location.

The weather service is currently located in backend/advice/weather_service.py.

The existing application and test code have been preserved without modification. Automated test results should be verified separately before assigning a final Pass or Fail status.

## Testing Results Summary

| Result | Number of Test Cases |
| --- | --- |
| Total Test Cases | 22 |
| Demonstrated with No Failure Reported | 19 |
| Failed | 2 |
| Partially Failed | 1 |

### Known Limitations

- T07: Physical sprinkler connection could not be verified because no physical sprinkler was available.
- T18: User account permission modification was not implemented.
- T21: Database exposure for grading introduced an account security limitation.

## Deployment

AquaThink is executed locally using Python and accessed through a web browser.

The frontend provides the user interface, while the Python backend handles application logic, location processing, weather data retrieval, watering recommendations, scheduling, sprinkler settings, and notification functionality.

The application uses Cloudflare D1 for database services and Open-Meteo for location and weather information.

The application can be accessed at:

    http://127.0.0.1:5000/login

The database verification interface is available at:

    http://127.0.0.1:5000/db_browser

Database verification access is intended for authorized project grading and development purposes only.
