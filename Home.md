# Welcome to the Javascript wiki!

## 1 Variables
Variables can hold values with any type of data. 

var: it is possible to redeclare variable. The scope is global or function level if it is declared inside the function.

let: We cannot redeclare variable. It is possible to reassign. The scope is function level or block level.

const: it is used to declare a constant, you cannot reassign it.

### 1.1 Operations
typeof(variable): is used to see the data type.

## 2 Condition 
### 2.1. If else
```
if(condition)
{
}
else{
}
```

## 3 Loop
### 3.1. while
```
let i= 0
while(i<10)
{
  i++
  console.log(" inside a loop")
}
```

### 3.2 Do while
The difference between do while and while is that in do while, one round of loop will run before it's condition. Put semi-colon after while() because when you write a double loop, you have to end your loop
```
do
{
}while();
```

### 3.3 For
Use for loop when you know how many times you have to run the loop.
```
for(let k=0, k<10; k++)
{
  console.log(k)
}
```

## 4. Arrays
Arrays are a collection of elements

To create a array of n elements. Here we are telling how much de length of that array should be and not initializing, so the n values are not defined.
```
Let exams = Array(n)
```
To create an object for this array
```
let exams = new Array(20, 50, 38)
// This is equal and valid to this:
let exams = [20, 50, 38]
```
To access the elements from this array
```
exams[0]   // would be 20
```

### 4.1. Operations
.length: To know how many elements the array has
.push(): Appends new elements to an array
.pop(): Removes the last element from an array
.unshift(): Inserts new elements at the start of an array 
.indexOf(): returns the index of the first occurrence of a value in an array.
.includes(): Determines whether an array includes a certain element, returns boolean.
.slice(): returns a section of an array. It takes two numbers, a range from minimum to maximum, where the maximum is not included
reverse(): to reverse an array.

### 4.2. Array Methods
**.reduce():** Calls the specified callback function for all the elements in an array. It takes two arguments. The first one is the function and the second is what value are you going to initialize the accumulator (sum). Buscar por internet Example:
```
exams.reduce((sum, exam)=>sum+exam, 0)
```
**filter():** The filter method calls the predicate function one time for each element in the array. Returns the elements of an array that meet the predicate function.
Example:
It filters with this condition (even number)
```
exams.filter(exam=>exam%2==0)
```
 You use this when you have a condition 

**map():** it will modify each and every value of array to new value.
Example:
```
exams.map(exam=>exam*3)
```

**sort():** To sort an array of string.
To sort numbers, we have to create a function inside the sort method, like this:
```
example=[7, 3, 15, 2]
    // Bubble sort algorithm 
example.sort((a,b)=> a-b) 
   // For descending number
example.sort((a,b)=> b-a) 
```
This a recursive function which will be applied to each and every method.

## 5 Functions
A block of code can be executed together by wrapping them in a module called function.
```
function add(a, b){
  return a+b
}
add(2, 3)
```
Anonymous functions only can be assigned to variables. This functions don't have a name.
```
let sumOfIntegers = function(c, d){
  return c+d
} 
```
Another way to write this is:
```
let sumOfNum = (c, d)=> c+d
sumOfNum(2, 3)
```

## 6. Strings

### 6.1. Operations
.length: The length of the string  
.slice(): Returns a section of a string. It takes two numeric arguments.  
.split(): Split a string into substring using the specified separator and return them as an array  
.trim: Removes whitespace in the beginning and end of a string  
.parseInt(): Converts a string to a integer.   
.toString(): Converts a number to sting  
.indexOf(): Returns the position of the first occurance of a substring. The first argument is the substring and the second argument is the position where to start (this is optional)  

To access a specific character in a string:
```
let str = "Hello"
str[0] // Output would be "H" 
```

To concatenate a string:
```
let newStr = str + " World"  // Output would be "Hello World"
```

## 7. Objects
An object is a collection of properties.
A property can be defined in key value. Key will be always a string and value can be any data type.

```
let book = {
  title: "Colors are great"
  authorFirstName: "Joe"
  authorLastName: "Smith"
  fullName: function(){
    this.authorFirstName + this.authorLastName   // Where "this" represents the object
  }
}
```
To access the title and fullName:
```
book.title
book.fullName()   //To executed the function
```
Another way to access is like an array:
```
book['title']
```
To update a property:
```
book.title = "This is the story of Bluey"
book.category = "Children"  // This will create a new property
```
To delete a property:
```
delete book.category 
```
To check if a property exist in an object:
```
'category' in book    // This will return a boolean
```

To print all the properties(values) of an object:

```
for(let key in book){
  console.log(person[key])
}
```
## 8. Class
```
class Person {
  age = 25
}

let person = New Person()  // To create the object
console.log(person.age) 
```
### 8.1. Getter method
To follow best practices, you can use the get methods
```
class Person {
  get age {
    return 25
  }
}
let person = New Person() 
console.log(person.age)   //This is a property and not a method, that is why we don´t use brackets
```

### 8.2. Constructor
A constructor is a method which executes when you create the object of the class.

```
class Person {
  constructor(firstName, lastName) {
    this.firstName = firstName     // the "this" keyword is used to create a property that you can use in the whole class
    this.lastName = lastName    // This is an instance property
  }
}
let person = New Person("Tim", "Smith")
```
### 8.3. Class methods
```
class Person {
  ....
  fullName(){
   this.firstName + this.lastName
  }
}
let person = New Person("Tim", "Smith")
console.log(person.fullName())   // Here we have to use the brackets because it is not a property
```

### 8.4. Export class
```
module.exports = class person
{
  ....
}
```

To use it in another file:
```
const Person = requiere('./filename.js')
```

### 8.5. Inheritance
one class can inherit/acquire the properties and method from another class.The main purpose of inheritance is to avoid duplicate code.  

If parent class has a constructor, child class has to implement the same constructor. That is a rule of inheritance, Inside this constructor we have to call you parent class constructor as first step. If the parent and the child class have the same method, then it will always choose the child method.
```
const Person = requiere('./filename.js')
class Employer extends Person
{
  constructor(firstName, lastName) {
    super(firstName, lastName)  // call the parent class constructor
  }
}
```
