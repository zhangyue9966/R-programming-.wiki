Main topics in this week:
1. Loop functions: lapply, apply, tapply, split, mapply
2. Debugger, Parts 1-3


### lapply
arguments: 1. a list x;(if not use as.list to coerce it to a list) 
           2. a function FUN; 
           3.others
*always return a list

### sapply
Same as lapply, only simplified the results(vectors or matrix instead).


### apply
Evaluate function ver the margin. (1:rows 2:columns)
### shortcuts:
rowSums=apply(x,1,sum)
colMeans=apply(x,2,mean)

## mapply
multivariate application of functions
It vectorizes a function that does not allow for vectorized arguments.

### tapply
`> str(split)
function (x, f, drop = FALSE, ...)` 









