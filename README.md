# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:17-10-2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
```
churn.html


<!DOCTYPE html>
<html>
<head>
    <title>CALCULATE CHURN RATE</title>
</head>
<body>
    <form method="post">
        {% csrf_token %}
        <h1>CHURN RATE CALCULATE</h1>
        <label>Customer at start</label>
        <input type="number" name="cstart" required>
        <br><br>
        <label>Customer Lost</label>
        <input type="number" name="clost" required>
        <br><br>
        <button type="submit">CALCULATE</button>
        <h3>cstart value is {{st}}</h3>
        <h3>clost value is {{lt}}</h3>
        <h3>churn rate is {{result}}%</h3>
    </form>
</body>
</html>

views

from django.shortcuts import render


def churn_rate(request):
    if request.method == "POST":
        cstart = int(request.POST.get("cstart"))
        clost = int(request.POST.get("clost"))
        if cstart != 0:
            churn = (clost / cstart) * 100
            print("customers at start=",cstart)
            print("customer lost=",clost)
            print("customer churn rate=",churn)
            return render(request,"churn.html",{"st":cstart,"lt":clost,"result":churn})
    return render(request,"churn.html")

```



## OUTPUT

![alt text](<Screenshot 2026-12-10 091045.png>)
![alt text](<Screenshot 2026-12-10 091059.png>)

## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


