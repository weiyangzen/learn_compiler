# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/check_memory_order.h

## Purpose
`check_memory_order.h` defines diagnostic macros that warn about invalid memory-order arguments for specific atomic operations.

## Important APIs/Data Structures
Macros are `_LIBCPP_CHECK_STORE_MEMORY_ORDER`, `_LIBCPP_CHECK_LOAD_MEMORY_ORDER`, `_LIBCPP_CHECK_EXCHANGE_MEMORY_ORDER`, and `_LIBCPP_CHECK_WAIT_MEMORY_ORDER`. They expand to `_LIBCPP_DIAGNOSE_WARNING` predicates over memory-order values.

## Control Flow
The macros attach compile-time diagnostics to function declarations or definitions. They do not change runtime execution or normalize orders.

## Dependencies
It depends on libc++ config for diagnostic attribute support and assumes `memory_order_*` names are visible where the macros are used.

## Integration Points
Atomic member functions and free functions use these macros to provide user-facing diagnostics while preserving standard signatures.

## Risks
Diagnostics are compiler-support-dependent and are warnings rather than hard errors. The exchange macro checks only the failure order argument; success-order validity remains part of caller responsibility and backend behavior.

## Test/Build Signals
Build/test signals include warnings for release/acq_rel loads or waits and acquire/consume/acq_rel stores, while valid orders compile without diagnostics.
