The following computation shows the simplest way to use this package.

Launch a Mathematica and load our package.

```Mathematica
In[1]:= <<GeoMeTry`
```
If this failed, please check if the package file is in one of the directories in `$Path`,
or follow the [[installation guide|Installation]].

We take a [Poincaré half-plane](https://en.wikipedia.org/wiki/Poincar%C3%A9_half-plane_model),
whose metric is

![Metric][metric]

Give it to function [[GmtAll]]
```Mathematica
In[2]:= GmtAll["p", IdentityMatrix[2] a^2 / y^2, {x,y}]
```
Evaluate it and there will be information:
```
  ** Declearing: pChristoffel
  ** Declearing: pRiemannTensor
  ** Declearing: pRicciTensor
  ** Declearing: pRicciScalar
```

What `GmtAll` do is automatically calling functions
[[ChristoffelSymbol]], [[RiemannTensor]], [[RicciTensor]] and [[RicciScalar]],
putting their returned object into variables shown above.

We use function [[GmtShow]] to show these tensors.
```Mathematica
In[3]:= pChristoffel // GmtShow
```
`Out[3]//TableForm=`  
![Gamma1][gamma1]  
![Gamma2][gamma2]

```Mathematica
In[4]:= pRiemannTensor // GmtShow
```
`Out[4]//TableForm=`  
![Riemann Tensor][riemann]

```Mathematica
In[5]:= pRicciTensor // MatrixForm
```
`Out[5]//MatrixForm=`  
![Ricci Tensor][ricci]

And finally the scalar curvature.
```Mathematica
In[6]:= pRicciScalar

Out[6]= -2/a^2
```

<!-- images -->
[metric]:http://www.sciweavers.org/tex2img.php?eq=g_%7B%5Calpha%5Cbeta%7D%3D%5Cleft%28%5Cbegin%7Barray%7D%7Bcc%7D%5Cfrac%7Ba%5E2%7D%7By%5E2%7D%260%5C%5C0%26%5Cfrac%7Ba%5E2%7D%7By%5E2%7D%5C%5C%5Cend%7Barray%7D%5Cright%29&bc=White&fc=Black&im=png&fs=18&ff=modern&edit=0

[gamma1]:http://www.sciweavers.org/tex2img.php?eq=%5CGamma%5E1_%7B%5Calpha%5Cbeta%7D%3D%5Cleft%28%5Cbegin%7Barray%7D%7Bcc%7D0%26-%5Cfrac%7B1%7D%7By%7D%5C%5C-%5Cfrac%7B1%7D%7By%7D%260%5C%5C%5Cend%7Barray%7D%5Cright%29&bc=White&fc=Black&im=png&fs=14&ff=modern&edit=0

[gamma2]:http://www.sciweavers.org/tex2img.php?eq=%5CGamma%5E2_%7B%5Calpha%5Cbeta%7D%3D%5Cleft%28%5Cbegin%7Barray%7D%7Bcc%7D%5Cfrac%7B1%7D%7By%7D%260%5C%5C0%26-%5Cfrac%7B1%7D%7By%7D%5C%5C%5Cend%7Barray%7D%5Cright%29&bc=White&fc=Black&im=png&fs=14&ff=modern&edit=0

[riemann]:http://www.sciweavers.org/tex2img.php?eq=%5Cbegin%7Barray%7D%7Bcc%7D%5Cleft%28%5Cbegin%7Barray%7D%7Bcc%7D0%260%5C%5C0%260%5C%5C%5Cend%7Barray%7D%5Cright%29%26%5Cleft%28%5Cbegin%7Barray%7D%7Bcc%7D0%26-%5Cfrac%7B1%7D%7By%5E2%7D%5C%5C%5Cfrac%7B1%7D%7By%5E2%7D%260%5C%5C%5Cend%7Barray%7D%5Cright%29%5C%5C%5Cleft%28%5Cbegin%7Barray%7D%7Bcc%7D0%26%5Cfrac%7B1%7D%7By%5E2%7D%5C%5C-%5Cfrac%7B1%7D%7By%5E2%7D%260%5C%5C%5Cend%7Barray%7D%5Cright%29%26%5Cleft%28%5Cbegin%7Barray%7D%7Bcc%7D0%260%5C%5C0%260%5C%5C%5Cend%7Barray%7D%5Cright%29%5C%5C%5Cend%7Barray%7D&bc=White&fc=Black&im=png&fs=14&ff=modern&edit=0

[ricci]:http://www.sciweavers.org/tex2img.php?eq=%5Cleft%28%5Cbegin%7Barray%7D%7Bcc%7D-%5Cfrac%7B1%7D%7By%5E2%7D%260%5C%5C0%26-%5Cfrac%7B1%7D%7By%5E2%7D%5C%5C%5Cend%7Barray%7D%5Cright%29&bc=White&fc=Black&im=png&fs=14&ff=modern&edit=0