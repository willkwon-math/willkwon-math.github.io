---
layout: post
comments: true
use_math: true
title: "Some theorems I like"
date:   2026-12-07 10:00:40 
---

 

As I have studied mathematics since 2013, there are many theorems that I like. I feel it is good to share some of those thoughts and show that there is more to mathematics than class materials. All of those are related to this course, and you could learn some of them by yourself or by taking the Directed Reading Program.


## 1. Arithmetic progression and Primes
<div>
About 2300 years ago, Euclid proved that there are infinitely many prime numbers. The proof is not that difficult. Suppose that $$\mathbb{P}=\{p_1,\dots,p_N\}$$ is the set of prime numbers. Define $$M=p_1\cdots P_N+1$$. Then $$M$$ is not divisible by any numbers in $$\mathbb{P}$$. So $$M$$ is prime, a contradiction. Hence $$\mathbb{P}$$ is infinite. We know that primes are of the form $$10n+1$$, $$10n+3$$, $$10n+7$$, and $$10n+9$$. One can use elementary number theory to show that there are infinitely many primes of the form $$10n+1$$ and $$10n+9$$.
 
Still, there is a possibility that $$10n+3$$ and $$10n+7$$ might have finitely many terms, but other terms may have infinitely many primes.
</div>

> **Question 1.** Do we have infinitely many primes of the form $$10n+3$$ and $$10n+7$$?

This question was successfully answered by Dirichlet. To show this, Dirichlet used an old idea from Euler in 1737. Euler observed that

$$ \sum_{n=1}^\infty \frac{1}{n^s}=\prod_{p\in\mathbb{P}} \frac{1}{1-p^{-s}}$$

for $$s>1$$.  From this, he proved that $$\mathbb{P}$$ is infinite. If $$\mathbb{P}$$ is finite, then

$$ \sum_{n=1}^\infty \frac{1}{n^s}=\frac{1}{1-p_1^{-s}}\cdot\frac{1}{1-p_2^{-s}}\cdots \frac{1}{1-p_N^{-s}}.$$

Letting $$s\rightarrow 1+$$, we get

$$ \sum_{n=1}^\infty \frac{1}{n}=\frac{1}{1-p_1^{-1}}\cdot\frac{1}{1-p_2^{-1}}\cdots \frac{1}{1-p_N^{-1}}.$$

However, the left-hand side diverges, a contradiction. Using this old idea, he introduced a so-called $$L$$-function to show that Question 1 holds. Surprisingly, this proof involves Fourier analysis, which generalizes our discussion on Fourier series in APMA 365. I did not fully understand the key argument and I don't remember what it was. However, it was enough for me to study Fourier analysis in more detail (and I really admire the professor somehow because of his passion for mathematics).


## 2. Randomness of subsets of $$[N]$$

After I learned the above theorems, I was fascinated to dive into the power of Fourier analysis. In 2014, Seoul had an International Congress of Mathematicians. There were so many interesting talks, but there was no chance that I could understand them all. I had a chance to listen to a talk by Professor Tom Sanders, who talked about a breakthrough upper bound on sets without $$3$$-term arithmetic progressions, which I will explain later. I realized that this area is called *additive combinatorics* and Terry Tao worked on that area before, so I thought that this could be a good chance to learn a wild of Fourier analysis.

Imagine that we choose a subset of $$A\subset [10]=\{1,2,\dots,10\}$$ whose cardinality is $$4$$. Then $$A$$ might be $$\{1,3,5,7\}$$ or $$\{1,2,7,9\}$$. One can find $$3$$-tuples from $$\{1,3,5,7\}$$ whose components are in an arithmetic progression. However, you can see that there are no such $$3$$-tuples from $$\{1,2,7,9\}$$. However, if you increase the cardinality condition on $$A$$, then one can guarantee that such $$3$$-tuples always exist. Now the question is

> **Question 2.** Given $$\delta \in (0,1)$$ and $$k\in\mathbb{N}$$, consider a subset $$A\subset [N]$$ with $$\lvert A\rvert=\delta N$$. For sufficiently large $$N$$, can we always guarantee that $$A$$ contains an arithmetic progression of length $$k$$?

I learned that such a theorem is called Szemeredi's theorem. The proof uses two different approaches; one was from combinatorics. The other was a dynamical systems approach. Both of them were out of my league since I am really bad at counting and I have no idea what a dynamical system is (I learned this after I came to Brown University in 2022). However, I wanted to know a bit more about brute-force calculations with a strong flavor of Fourier analysis. In this line, Roth first proved a quantitative result when $$k=3$$. At a glance, I thought it was another version of Dirichlet's theorem, so I decided to read it during the summer and to present this material to my undergraduate math club that I made. Until that time, I didn't realize that this was one of my terrible decisions. While the calculation itself is not that difficult, conceptually, there are lots of blocks that I should get through.

Similar to the Dirichlet theorem on arithmetic progressions, it also uses Fourier analysis on the cyclic group $$\mathbb{Z}_n$$. However, the situation is more complicated since we need to distinguish fake arithmetic progression pairs, as $$\mathbb{Z}_n$$ is a cyclic group. Furthermore, a novel idea due to Roth was quite delicate for me to understand, which is the so-called density increment argument. In any case, to know part of this math, I reached out to one of the professors in my department. He carefully listened to what I tried to know, and he shared his idea to understand this material. Two years later, I didn't realize that he would be my master's thesis advisor, whom I have kept in touch with for more than 10 years.


## 3. The least action principle and Hilbert's 19th problem

After I learned PDEs, I was curious how to solve the Laplace equation in a general domain. In APMA 365, you learned how to solve the Laplace equation in a rectangular domain and in an annular domain. However, many physical domains are not of that form. Is there any general principle to guarantee the existence of solutions to the Laplace equation on a bounded domain?

This idea was proposed by Dirichlet. He considered the following energy functional

$$ \mathcal{I}[u]=\frac{1}{2}\int_{\Omega} \lvert\nabla u\rvert^2\,d{x} $$

and claimed that the minimizer $$u$$ satisfying

$$ \min_{v\in\mathcal{A}}\mathcal{I}[v] =\mathcal{I}[u]$$

is a solution to the Laplace equation on a bounded domain. Here

$$ \mathcal{A}=\{u : u\vert_{\partial\Omega}=g\}. $$

Such a functional is called the *energy functional*.  How could this be a solution to the problem? To see this, let $$v$$ be any function that vanishes on the boundary. Since $$u$$ is a minimizer, it follows that

$$ \mathcal{I}[u]\leq \mathcal{I}[u+\varepsilon v] $$

for any $$\varepsilon\in \mathbb{R}$$. Hence it follows that

$$ \frac{1}{2}\int_\Omega \lvert\nabla u\rvert^2\,d{x}\leq \frac{1}{2}\int_\Omega \lvert\nabla u\rvert^2 +\varepsilon \int_\Omega \nabla u\cdot \nabla v\,d{x}+\frac{1}{2}\varepsilon^2\int_\Omega \lvert\nabla v\rvert^2\,d{x}.  $$

Since $$\varepsilon \in \mathbb{R}$$ is arbitrarily, one can conclude that

$$ \int_\Omega \nabla u \cdot \nabla v\, dx=0$$

for all $$v$$ satisfying $$v\vert_{\partial\Omega}=0$$. Integration by parts gives

$$ \int_\Omega (\Delta u)v\, dx=0 $$

for all $$v$$. This shows that $$\Delta u=0$$ in $$\Omega$$ and $$u=g$$ on $$\partial \Omega$$. However, there is a serious logical issue. Dirichlet thought that the minimizer always exists, as he believed that nature will follow the principle of least action. However, Weierstrass and Hadamard found that such a procedure does not always work. After 30 years, Hilbert found a way to fix this approach.

In another research direction, harmonic functions $$\Delta u=0$$ have better regularity. One can show that $$u$$ is infinitely differentiable in $$\Omega$$. Because of this, in 1900, Hilbert proposed the following question.

> **Question 3.** Consider a regular function $$F:\mathbb{R}^n\rightarrow\mathbb{R}$$. Does a minimizer of the functional
>
> $$ \inf_{u\in\mathcal{A}} \int_\Omega F(\nabla u)\,d{x} $$
>
> infinitely differentiable?

Note that $$F(x)=\lvert x\rvert^2$$ reduces to the harmonic function case. This problem was successfully developed by many mathematicians for 50 years, and this problem was successfully solved by John Nash (the famous guy, who made a breakthrough in algebraic geometry, geometry, and game theory in economics) and Ennio De Giorgi at the same time. I first learned the technique of later refinement of De Giorgi, so-called Moser iteration, to show this result, and later I learned De Giorgi iteration. I still think De Giorgi's original idea contains its mathematical beauty, which is why I decided to learn PDEs in theory more. Still, I don't know the idea of Nash's method yet.


## 4. Now?

I am now working on partial differential equations that describe the universe and plasma. Also, I worked on the interface dynamics between oil and water in the sand. Those mathematical structures bring many questions on physical validity as well as mathematical language development. I will work on these problems as I have for 10 years.

## Reference guides

If you want to learn more theoretical knowledge, it would be better to learn Math1010 first. Later, one may try to read Stein and Shakarchi's Fourier analysis textbook or [lecture notes](https://math.uchicago.edu/~luis/pdenotes.pdf) by Luis Silvestre.

## AI disclosure

I have used AI to check that my manuscript is educational. Regardless, I think it is worth sharing.
