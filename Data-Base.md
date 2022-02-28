Our goal is to create a CRUD Database that stores journal entries for students to track their learning, schedules and tasks.

Classes incorporated in the database

1. SQLDialect.java -> allows for communication between Java and the SQL package utilizing a package called Hibernate.
 * HIbernate is throwing an "unable to parse SQLDialect.java exception"
2. JournalEntry.java ->defines the entry of the "JournalEntry" object into the sql database, gives it the properties of String email, String name, and a String entry (which has the journal entry messages and stuff)
3. JournalJPA.java -> an interface, extends the core JPARepository java class, allows for searching of the database using native SQL queries
4. JournelSQL.java -> creates an object of JournalJPA and uses it to create methods like save, delete, listAll, etc. Essentially the parent functionality for every JournalEntry object
5. JournalDBController.java -> connects to the database
[9:08 PM]
6. /controllers/JournalsBackendControllers -> puts all of the above into "one", has the API endpoints for saving, creating, deleting, updating, etc. Essentially this is where, if it all worked, the html would call the api points and allow for the database  to be used

