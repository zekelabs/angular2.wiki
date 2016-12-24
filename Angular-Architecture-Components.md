###Module
* Block of code which can be used to perform a single task.
* Angular apps are called as modules.
* Applications are built using modules
    `export class AppComponent { }`
* The export statement specifies that it is a module and its AppComponent class is defined as public & can be accessed from anywhere else 

###Component
* A component is a controller class with a template which is apparently the view of the webpage.
* A component renders data to view thus doing dependency injection.
* To register component, we use @Component annotation & break down application into multiple parts.
* selector - creates an instance of the component where it finds the name
* template - This provides view name
* styleUrls - Provides css paths

###
* The component's view or .html page can be defined as template
    `<div>`
       `Your name is {{title}}`
    `</div>`

###Metadata
* Way of processing the class
* We use metadata with the class to tell Angular that it's a component. @Component.
* @Component is a decorator which uses configuration object to create the component & its view.

###Data Binding
* This is a process of coordinating application data values between sources & target HTML elements.
* It combines the template parts with components parts & template HTML.
  - Interpolation : Display component value within the div tags
  - property-binding : Passes the property of parent to the property of child
  - event-binding : 
  - Two way binding : using ng-model 

###Service
* Services are nothing but JavaScript functions that are responsible for doing specific task.
* Angular services are injected using Dependency Injection.
* These guys perform something specific - logging service, data service, message service

###Directive
Directive is a class that represents metadata
* Component Directive - creates controller
* Decorator Directive - It decorates the elements using additional behavior.
* Template Directive - Converts html into reusable template   

###Dependency Injection
* Design pattern that passes an object as dependencies in different components across the application.
