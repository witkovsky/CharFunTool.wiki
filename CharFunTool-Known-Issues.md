## Hypergeom1F1MatApprox.m & Hypergeom2F1MatApprox.m
* The approximate algorithms are based on  Butler and Wood: Laplace approximations for hypergeometric
functions with matrix argument. The Annals of Statistics 2002. 

* The version used with complex parameters (necessary for computing the noncentral CFs) does not work properly (due to the MATLAB standard of using the multivalued functions ?). 

* Moreover, the CFs computed by the approximate hypergeometric functions 1F1(a;b;X) and/or 2F1(a,b;c;X) are biased (as CFs are shrinked to 0). Try to find better calibration, cf(t) -> cf(const*t)?

## HypergeompFqMat.m 
* The algorithm was modified from the MATLAB code source provided by Plamen Koev. Works nicely for small set of parameters, in general it could not converge or converges very slowly. 

* The MEX / C version, adapted for computing also with the complex parameters, would be beneficial. See MHG package by P. Koev: 

* http://www-math.mit.edu/~plamen/software/mhgref.html

## cf2DistBV.m
* Works only for non-negative distributions. Integration should be properly corrected according to the general Gil-Pelaez formula.

