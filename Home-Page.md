# Vasp Errors 

A list of resources: 
* [Delocalised Physcist](https://dannyvanpoucke.be/vasp-errors-en/)

| Exact Wording |  Location  |  Solution      |    Comments  |
| --------------| -------- |--------------- |  ------------|
| `VERY BAD NEWS! internal error in subroutine SGRCON` | STDOUT |Increase symprec, or witch to `ISYM=0`| Symmetry related, can be fixed in higher-level WorkChain | 

