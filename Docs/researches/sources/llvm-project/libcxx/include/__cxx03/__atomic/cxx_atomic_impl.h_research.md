# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/cxx_atomic_impl.h

## Purpose
`cxx_atomic_impl.h` is libc++'s low-level bridge from standard atomic operations to compiler builtins or C11 atomic intrinsics.

## Important APIs/Data Structures
It defines `__cxx_atomic_base_impl<T>`/`__cxx_atomic_impl<T>`, volatile assignment helpers, `__cxx_atomic_init`, fences, store/load/load_inplace, exchange, weak/strong compare-exchange, fetch add/sub/and/or/xor, `__to_failure_order`, and `__cxx_atomic_is_lock_free`.

## Control Flow
For GCC-style atomics, functions call `__atomic_*` builtins with orders converted by `__to_gcc_order` and pointer arithmetic scaled by pointee size. For C11 atomics, functions call `__c11_atomic_*` intrinsics with enum order values. Both paths expose the same wrapper API to higher layers.

## Dependencies
It depends on memory-order definitions, GCC-order conversion, `addressof`, pointer/integral type traits, conditional selection, and configuration macros that choose the available backend.

## Integration Points
This header is consumed by `atomic_base`, `atomic_flag`, and contention types. It isolates compiler-specific atomic syntax so the standard facade can stay backend-neutral.

## Risks
Backend selection and order conversion must be exact, especially for compare-exchange failure orders. Pointer fetch arithmetic differs between GCC builtins and C11 paths. Volatile object initialization uses byte-wise assignment to accommodate volatile storage.

## Test/Build Signals
Build signals include compiling under GCC-style and C11-atomic compiler modes. Test signals include all atomic primitive operations, pointer arithmetic scaling, lock-free query results, compare-exchange expected updates, and fence emission under targeted codegen tests.
