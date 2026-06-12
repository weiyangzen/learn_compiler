# Research: sources/gcc/libitm/dispatch.h

## Purpose
Defines libitm's transactional dispatch abstraction and macro machinery that generates ABI entrypoints for loads, stores, `memcpy`, `memmove`, and `memset`.

## Important APIs/Data Structures
Key types are `method_group` and `abi_dispatch`. `abi_dispatch` exposes `begin_or_restart`, `trycommit`, `rollback`, `snapshot_most_recent`, `closed_nesting_alternative`, `supports`, `memmove_overlap_check`, and the `ls_modifier` enum. Macro families such as `CREATE_DISPATCH_METHODS` and `CREATE_DISPATCH_FUNCTIONS` synthesize the large ABI surface.

## Control Flow
Compiled TM methods subclass `abi_dispatch`, implement the lifecycle hooks, then inherit generated virtual and static barrier methods. External `_ITM_*` functions delegate into the active dispatch object or class methods.

## Dependencies
Depends on `libitm.h` for ABI types and `common.h` for allocation/helpers. Method implementations in `method-gl.cc`, `method-ml.cc`, and `method-serial.cc` supply concrete behavior.

## Integration Points
This header is the bridge between compiler-emitted `_ITM_*` calls and backend-specific TM algorithms. It also groups backends through `method_group` lifecycle hooks.

## Risks
The macro-generated surface is large and easy to desynchronize with ABI expectations. Comments note cache-footprint tradeoffs for the many virtual methods.

## Test/Build Signals
Exercised indirectly by all runtime and testsuite calls into `_ITM_R*`, `_ITM_W*`, `_ITM_memcpy*`, `_ITM_memmove*`, and `_ITM_memset*`.
