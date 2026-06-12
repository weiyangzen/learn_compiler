# Research: sources/gcc/libvtv/testsuite/other-tests/temp_deriv2.cc

## Purpose
This is the non-template sibling of `temp_deriv.cc`. It performs the same attack pattern but uses runtime `int i = TPID` instead of template parameter specialization, changing the source-level shape of the class names and symbol mangling while preserving the vptr attack behavior.

## Important APIs/Data Structures
- Important types and helpers mirror `temp_deriv.cc`: `base`, `derived`, `derived2`, global pointers, and `exchange_vtptr`.

## Control Flow
The control flow is the same as the template version: perform harmless swap cycles, verify normal dispatch, forge a first accepted call by swapping `bp` and `dp`, then make the second forged call that should fail verification.

## Dependencies
It depends on `assert`, raw vptr manipulation, and VTV-instrumented virtual dispatch.

## Integration Points
This gives the shell harness a second code shape for the same attack semantics, helping catch regressions tied to template versus non-template symbol generation.

## Risks
- Like the template sibling, it relies on undefined-behavior object mutation as the attack mechanism.

## Test/Build Signals
The expected signal is exactly the same as `temp_deriv.cc`: first forged call accepted, second forged call rejected.
