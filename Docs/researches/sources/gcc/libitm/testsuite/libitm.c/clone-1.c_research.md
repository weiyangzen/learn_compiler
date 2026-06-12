# Research: sources/gcc/libitm/testsuite/libitm.c/clone-1.c

## Purpose
Checks TM clone lookup behavior for `transaction_pure` and `transaction_callable` functions.

## Important APIs/Data Structures
Defines `pure` and `callable`, then calls `_ITM_getTMCloneSafe` on both.

## Control Flow
The test expects `_ITM_getTMCloneSafe(&pure)` to return the original function and `_ITM_getTMCloneSafe(&callable)` to return a non-null transactional clone pointer.

## Dependencies
Depends on libitm clone-table registration and compiler support for emitting clones of `transaction_callable` functions.

## Integration Points
Exercises ABI declarations in `libitm.h` and whatever clone registration machinery is present elsewhere in libitm/GCC.

## Risks
The test only checks existence/basic mapping, not actual execution of the clone entrypoint.

## Test/Build Signals
Direct testsuite signal for TM clone discovery and compiler/runtime coordination.
