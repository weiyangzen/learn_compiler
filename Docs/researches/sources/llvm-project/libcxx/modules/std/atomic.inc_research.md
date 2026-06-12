# Research: sources/llvm-project/libcxx/modules/std/atomic.inc

## Purpose
`sources/llvm-project/libcxx/modules/std/atomic.inc` is a libc++ C++20 module fragment that exports atomic operations and memory ordering for the primary `std` module.

## Important APIs/Data Structures
- Exports declarations from namespace `std` using `using std::...` declarations, with nested `std::ranges` exports where the header owns ranges customization points.
- Observed exported names include `memory_order`, `memory_order_acq_rel`, `memory_order_acquire`, `memory_order_consume`, `memory_order_relaxed`, `memory_order_release`, `memory_order_seq_cst`, `kill_dependency`, `atomic_ref`, `atomic`, `atomic_compare_exchange_strong`, `atomic_compare_exchange_strong_explicit`, `atomic_compare_exchange_weak`, `atomic_compare_exchange_weak_explicit`, `atomic_exchange`, `atomic_exchange_explicit`, `atomic_is_lock_free`, `atomic_load` and 79 more.
- Total distinct `using` targets observed in this fragment: 97.
- Source comments identify standard clauses or groups such as: `===----------------------------------------------------------------------===//`; `===----------------------------------------------------------------------===//`; `[atomics.order], order and consistency`; `[atomics.ref.generic], class template atomic_ref`; `[atomics.ref.pointer], partial specialization for pointers`.

## Control Flow
- The generated module interface includes this `.inc` fragment; its top-level `export` block contributes declarations to the `std` export namespace.
- Most lines are declarative `using` exports rather than runtime control flow.
- Feature-test and configuration preprocessor gates select newer or optional declarations before export.

## Dependencies
- Depends on the corresponding libc++ header having already declared each exported entity before this fragment is included into the generated module interface.
- Uses `_LIBCPP_USING_IF_EXISTS` for conditional platform/header availability where appropriate.
- Important conditions: `#if _LIBCPP_HAS_CHAR8_T`; `#if _LIBCPP_HAS_WIDE_CHARACTERS`; `#ifndef _LIBCPP_NO_LOCK_FREE_TYPES`.

## Integration Points
- Listed in `sources/llvm-project/libcxx/modules/CMakeLists.txt` as part of `LIBCXX_MODULE_STD_SOURCES`.
- Copied into the generated module directory and included by the generated module interface unit during `generate-cxx-modules`.

## Risks
- Export drift is the main risk: adding, removing, or renaming a header declaration without updating this fragment changes module/header parity.
- Incorrect feature guards can export names in language modes or platform configurations where the declarations do not exist.
- Fragments with ranges or version-gated facilities must preserve nested namespace structure so module users see the same lookup behavior as header users.

## Test/Build Signals
- Build signal: `generate-cxx-modules` should copy this fragment and the generated module interface should compile when it includes it.
- Test signal: importing `std` should make the listed `atomic` facilities reachable in the expected namespace and language mode.
