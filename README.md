# Strict comparison and variance corrections for first passage percolation with a large common shift

Paper: [main.pdf](paper/main.pdf)

Yitzchak Shmalo

Take first passage percolation on Z^d, d >= 2, with passage times r + X, where X is integrable and bounded below and the
shift r is large. Write mu_X(r) for the time constant in a coordinate direction.

- If X and Y have different laws and X is smaller than Y in the increasing concave order, then mu_X(r) < mu_Y(r) for all
  large r. No condition is put on the atoms at the minima.
- The difference r + E X - mu_X(r) is of the order of E min((X - X')^2/r, |X - X'|), where X' is an independent copy
  of X.
- With finite variance it is asymptotic to a constant times Var(X)/r. The constant depends only on the dimension, is at
  least 1 and is asymptotic to (1/2) log d. When P(X > r) is regularly varying with index in (-2,-1), the difference is
  asymptotic to a constant times r P(X > r).

The case of bounded X is in the earlier paper
https://github.com/yspennstate/first-passage-time-constant-large-shift.

The paper is `paper/main.pdf`, with source `paper/main.tex`.
