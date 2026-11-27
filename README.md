# Calculator-by-MatchCase
Developed a basic calculator using Python's match-case statement to preform arithmetic operations such as addition, substraction, multiplication, and division. This project demonstrate the use of conditional statements, user input, and basic Python programming concepts.

print("enter + for add")
print("enter - for sub")
print("enter * for mul")
print("enter / for div")

symbol=input("enter any symbol")
match symbol:
    case "+":
        a=int(input("enter any number"))
        b=int(input("enter any number"))

        add=a+b
        print("addition is",add)
    case "-":
        a=int(input("enter any number"))
        b=int(input("enter any number"))

        sub=a-b
        print("substraction is",sub)
    case "*":
        a=int(input("enter any number"))
        b=int(input("enter any number"))

        mul=a*b
        print("multiplication is",mul)
    case "/":
        a=int(input("enter any number"))
        b=int(input("enter any number"))

        div=a/b
        print("division is",div)

    case _:print("invalid")

    
