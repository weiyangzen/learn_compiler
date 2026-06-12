# Research: sources/gcc/libvtv/testsuite/other-tests/temp_deriv.cc

## Purpose
This testcase is the template-instantiated single-process version of the vptr-swapping attack. It uses `TPID` as a template parameter so multiple instantiations can be compiled independently by the shell harness.

## Important APIs/Data Structures
- Important types are `base<TPID>`, `derived<TPID>`, `derived2<TPID>`, and the global pointers `bp`, `dp`, `dbp`.
- `exchange_vtptr` performs the raw vptr swap.

## Control Flow
`main` first exercises some benign swap-and-restore pairs, then verifies normal dispatch, swaps `bp` and `dp`, calls through `bp` expecting a semantically different but VTV-accepted result, and then calls through `dp`, which the shell harness expects to terminate the program before the trailing printfs matter.

## Dependencies
It depends on templates, `assert`, and VTV-generated verification on the virtual `inc()` calls.

## Integration Points
This is one of the shell-run pass/fail attack cases. The harness treats a run that prints `Pass first attack!` and then dies on the second attack as success.

## Risks
- The test deliberately mutates object vptrs, so it is checking policy under undefined behavior rather than standard C++ correctness.

## Test/Build Signals
The expected signal is success through the first forged call and verification failure on the second.
