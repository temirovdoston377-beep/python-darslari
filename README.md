# python-darslari
python darslari o'rganyapman
#def qoshish(a,b):
   # print(a+b) if agar degani
                 #else yoki degani
#qoshish(6,7)
#def add(a,b):
    #if a>b:
        #return a+b
    #else:
       # return a-b
#print(add(2,3))
#print(add(5,6))
#def recursive_factorial(n):
# return recursive_factorial(n) cheksiz funksiya
#print(recursive_factorial(5))
#rekursiv funksiya
#def recursive_factarial(n):
  #  if n == 1:
     #   return 1
   # return n * recursive_factarial(n - 1) #cheklangan funksiyaa
#print(recursive_factarial(5))
#iteratif funksiya
#n=4
#s=1
#for i in range(1,n+1):
    #s*=i
#print(s)
#lambda  funksiyasi
#mul=lambda a,b: a*b
#print(mul(3,2))
#print((lambda a,b:a*b)(2,3)) #qisqa usuli
#def add(a,b=10):
   #return a+b
#print(add(3,4))
#print(add(5))
#def add(a,b,c,d,e,f,g=25):
   # return a+b+c+d+e+f+g defoult funksiya
#print(add(1,2,3,4,5,6,7))
#def add(*args):
   # return sum(args)     args yani cheksiz argument bolsa
#print(add(2,3,4,5,6,7,8,9))
#def add(*args,**kwargs):
  # print(args)
  # print(kwargs.values())
#print(add(1,2,3,4,5,6,7,8,a=2,b=3,c=4,d=5,e=6,f=7,g=8,h=9))
#filter
#l=[2,3,4,5,6]
#print(l)
#def f1(a):
    #return a%2==0
#print(list(filter(f1,l)))
#print(list(filter(lambda x: x % 2 == 0, l))) #lampda function korinishda
#a=[1,2,3,4,5]
#print(*a)
#print(*list(map(lambda i: i*2,a)))
#print(*list(map(lambda i: i+1 if i & 1 else i+2,a)))
#print(*list(map(lambda i: i+(1 if i & 1 else 2),a)))

#map ichida bir nechta argumet kelsa chi
#a1=[1,2,3]
#a2=[4,5,6]
#print(list(map(lambda x,y:x+y,a1,a2)))
#def number_to_day(number: int) -> str:
   # days=["Monday","tuesday","friday","wednesday","thursday","saturday","sunday"]
   # return days[number-1]
#l=[1,2,3,4,5,6,7]
#result=list(map(number_to_day,l))
#print(result)


#tengmi=lambda a,b: a==b
#print(tengmi(5,5))
#print(tengmi(5,7))

#n=input("snni kiriting").split()
#float_sonlar=list(map(float,n))
#int_sonlar=list(map(int,n))
#print(float_sonlar)
#print(int_sonlar)

def yoqilgi_safri(n):
    return 6*n/100
n=int(input("n ni kiriting km:"))
print(f"Avtomobil {n} km yurgandagi yoqilgi sarfi",yoqilgi_safri(n))



