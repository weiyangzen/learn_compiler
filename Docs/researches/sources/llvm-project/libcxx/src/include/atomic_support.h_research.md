# Research: sources/llvm-project/libcxx/src/include/atomic_support.h

## Purpose
This header provides small internal atomic primitives for libc++ source files that need atomic operations without depending directly on public `std::atomic` machinery.

## Important APIs and Data Structures
It defines `_LIBCPP_HAS_ATOMIC_BUILTINS` when compiler builtins are available and defines `__libcpp_atomic_order` values. The helper APIs are `__libcpp_atomic_store`, `__libcpp_relaxed_store`, `__libcpp_atomic_load`, `__libcpp_atomic_add`, `__libcpp_atomic_exchange`, and `__libcpp_atomic_compare_exchange`.

## Control Flow
When atomic builtins and threads are enabled, helpers forward to `__atomic_*` builtins with the requested memory order. Otherwise, they compile to plain load/store/add/exchange/compare-exchange operations and ignore memory-order parameters. A warning is emitted when threaded builds lack atomic builtins.

## Dependencies
The header includes libc++ config and `<memory>` for related relaxed-load support. It depends on compiler-provided `__atomic` builtins, GCC/Clang feature macros, and `_LIBCPP_HAS_THREADS`.

## Integration Points
`refstring.h` uses `__libcpp_atomic_add` for reference counts. Other libc++ source internals can use these helpers for ABI support types where introducing public atomic types would be undesirable.

## Risks
The fallback path is not thread-safe and is only acceptable when threads are disabled or atomics are unavailable in unsupported configurations. Memory order enum values must match compiler builtin constants in the builtin path. Compare-exchange uses weak comparison (`true` parameter), so callers must be prepared for weak semantics.

## Test and Build Signals
Threaded builds should compile with builtin atomics and exercise store/load/add/exchange/compare-exchange under concurrent stress. Non-threaded or no-builtin configurations should at least compile and validate single-threaded behavior. Warning coverage matters for unsupported threaded builds without atomics.
