# Research: sources/llvm-project/libcxx/include/__atomic/support.h

## Purpose

Defines the internal atomic support selection layer for libc++. It documents the required `__cxx_atomic_*` backend surface, chooses the GCC builtins or C11 atomic implementation based on configuration macros, and wraps the selected backend in `__cxx_atomic_impl` for use by higher-level atomic classes.

## Important APIs and Data Structures

The important data structure is `__cxx_atomic_impl<_Tp, _Base>`, which inherits from `__cxx_atomic_base_impl<_Tp>` and supplies default and value constructors. The comment block is also part of the header contract: it enumerates required operations such as fences, init, load/store, exchange, compare-exchange, fetch add/sub, and bitwise fetch operations.

## Control Flow

At preprocessing time the header selects `<__atomic/support/gcc.h>` when `_LIBCPP_HAS_GCC_ATOMIC_IMP` is set, otherwise `<__atomic/support/c11.h>` when `_LIBCPP_HAS_C_ATOMIC_IMP` is set. After backend inclusion, it defines the thin implementation wrapper so the rest of libc++ can name a stable atomic storage type independently of backend details.

## Dependencies

Depends on `<__config>` and on one of the backend headers. The selected backend is responsible for `memory_order`, `ptrdiff_t`, address helpers, and compiler or C11 atomic primitives.

## Integration Points

Included by libc++ atomic headers such as `atomic`, `atomic_ref`, and lock-free helpers. It is the internal bridge between the standard library's public atomic API and the platform compiler/runtime atomic implementation.

## Risks

The backend contract is broad and duplicated for volatile and non-volatile objects, so backend drift can break seemingly unrelated atomic overloads. Configuration mistakes can select the wrong implementation or fail to provide required lock-free and compare-exchange semantics.

## Test/Build Signals

Builds should cover both GCC builtin and C11 backend configurations where available. Atomic tests should exercise volatile/non-volatile operations, pointer arithmetic fetches, memory-order combinations, lock-free queries, and C++03 versus modern constructor behavior.
