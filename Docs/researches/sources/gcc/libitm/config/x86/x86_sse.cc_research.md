# Research: sources/gcc/libitm/config/x86/x86_sse.cc

## Purpose
Implements SSE-width transactional load/store barrier wrappers for `_ITM_TYPE_M64` and `_ITM_TYPE_M128`. It extends the dispatch-based barrier ABI to common x86 vector widths.

## Important APIs/Data Structures
The file expands `CREATE_DISPATCH_FUNCTIONS_T_MEMCPY(M64, GTM::abi_disp()->, )` and `CREATE_DISPATCH_FUNCTIONS_T_MEMCPY(M128, GTM::abi_disp()->, )`, and defines `_ITM_LM64` and `_ITM_LM128` as load-barrier helpers that call `GTM_LB`.

## Control Flow
There is little bespoke logic: the macros generate the transactional load/store entry points using memcpy-style memtransfer helpers, and the explicit `_ITM_LM64`/`_ITM_LM128` functions emit load barriers for the corresponding vector objects.

## Dependencies
Includes `libitm_i.h` and `dispatch.h`. It relies on the active dispatch object returned by `abi_disp()` and on the macro machinery shared with other barrier implementations.

## Integration Points
This file is part of the x86 SIMD barrier surface exposed to instrumented code. Along with `x86_avx.cc`, it lets the runtime handle transactional accesses to vector types through the same dispatch abstraction as scalar memory operations.

## Risks
The code currently chooses memcpy-based handling instead of more specialized SIMD-aware implementations, so performance may lag even if semantics are correct. As with other dispatch-generated barriers, mismatches in macro expansion can create missing-symbol issues that are only visible at link or runtime.

## Test/Build Signals
Build success is usually straightforward. Runtime tests should exercise transactional vector loads/stores and barrier-only loads for both 64-bit and 128-bit SIMD objects.
