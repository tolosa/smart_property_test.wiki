# Problem

To complete this challenge you will need to create a ruby on rails application which allows for the simple CRUD of property records. The backend server including initial HTML page loads will be performed by rails while subsequent data that should be loaded must come from JSON REST calls (e.g. table search).

You must create a model for property objects as follows:

**Property:**

* Name
* Description
* Address

You should create a subunit model as well

**Unit:**

* Unit Number
* Area

Each property can have multiple units but a unit can belong to only one property. You may add as many fields to your models and model your data however you feel necessary.

## Create a web application

Property index page that lists the properties in the database

Property new page which has a form to create a property with units included as part of the same "submit" action

Property edit which loads a similar form to edit property details including the deletion of units

Property Archive function (default scope to exclude archived properties)

Each property entry in the table should be expandable to show units included in that property

Units should be editable via a modal window.

Also, the list of properties should have a search function which allows properties to be filtered by any attribute including those of units (hint: use a tool like Ransack).

### Additional requirements:

Bootstrap should be used to provide better styling

Full test coverage of models and controllers including coverage report by a gem, like simplecov

Full Readme with installation instructions

PostgreSQL database

TDD with Rspec, Guard, FactoryBot

### Bonus points:

Use angular bootstrap UI for the tables

Use a standard datatable implementation

Asking great questions and being self-driven through the process

Having good design sense to layout your application without the input of a designer

### Encouraged:

You get more credit for setting up and configuring standard libraries and solutions than for "rolling your own"

You get extra credit for dockerizing your suite of services so that we can run the application using docker-compose

You get extra credit based on the quality of your documentation and code comments including outlining design patterns used

### Submitting:

Send a link to a public or private git repository which we will be able to clone and review. Note, the application MUST be runnable using the instructions provided in the README.md