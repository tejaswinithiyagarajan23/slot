# EX03 Timetable
=======

## Date:02-12-2024
## reg:26000807
## name: Tejaswini T

## AIM
To write a html webpage page to display your slot timetable.

## ALGORITHM
### STEP 1
Create a Django-admin Interface.

### STEP 2
Create a static folder and inert HTML code.

### STEP 3
Create a simple table using ```<table>``` tag in html.

### STEP 4
Add header row using ```<th>``` tag.

### STEP 5
Add your timetable using ```<td>``` tag.

### STEP 6
Execute the program using runserver command.

## PROGRAM
```
DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Weekly Timetable</title>
  <style>
  table {
    margin: 0 auto;
  }
</style>
</head>
<body>
    <img src="/static/logo.png" height="100" width="540" 
    < <h1>My Weekly Timetable</h1>

  <table border="1">
    <thead>
      <tr>
        <th>Time</th>
        <th>Monday</th>
        <th>Tuesday</th>
        <th>Wednesday</th>
        <th>Thursday</th>
        <th>Friday</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>9:00–10:00</td>
        <td>Math</td>
        <td>Science</td>
        <td>English</td>
        <td>Math</td>
        <td>History</td>
      </tr>
      <tr>
        <td>10:00–11:00</td>
        <td>English</td>
        <td>Math</td>
        <td>Geography</td>
        <td>Science</td>
        <td>Art</td>
      </tr>
      <tr>
        <td>11:00–12:00</td>
        <td>Science</td>
        <td>History</td>
        <td>Math</td>
        <td>English</td>
        <td>Computer</td>
      </tr>
      <tr>
        <td>12:00–1:00</td>
        <td colspan="5">Lunch Break</td>
      </tr>
      <tr>
        <td>1:00–2:00</td>
        <td>Computer</td>
        <td>Art</td>
        <td>Physical Education</td>
        <td>History</td>
        <td>Science</td>
      </tr>
    </tbody>
  </table>
</body>
</html>
```

## OUTPUT
<img width="1426" height="495" alt="image" src="https://github.com/user-attachments/assets/6a4ac503-6677-4e71-b405-5c9dd58dfcfc" />

![alt text](image.png)
## RESULT
The program for creating slot timetable using basic HTML tags is executed successfully.
