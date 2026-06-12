# Research: sources/gcc/libstdc++-v3/include/bits/atomic_base.h

## Purpose
This header is the foundational atomics layer for libstdc++. It defines `memory_order`, atomic fences, `atomic_flag`, base implementations for integral and pointer atomics, floating-point atomic support, and `atomic_ref` infrastructure. It is the core type-and-operation substrate behind `<atomic>`.

## Important APIs/data structures
- `enum class memory_order` or legacy `enum memory_order`
  - Defines `relaxed`, `consume`, `acquire`, `release`, `acq_rel`, and `seq_cst`.
  - Helper operators combine the order with internal modifiers for hardware lock elision flags.
- Memory-order helpers:
  - `__cmpexch_failure_order2`, `__cmpexch_failure_order`, and `__is_valid_cmpexch_failure_order`.
- Fence and dependency APIs:
  - `atomic_thread_fence`, `atomic_signal_fence`, and `kill_dependency`.
- `struct __atomic_flag_base` and `struct atomic_flag`
  - POD-compatible base storage plus `test_and_set`, `clear`, optional `test`, and optional `wait`/`notify_one`/`notify_all`.
- `template<typename _ITp> struct __atomic_base`
  - Integral atomic base with aligned storage `_M_i`.
  - Exposes assignment/conversion, arithmetic/bitwise operators, `is_lock_free`, `store`, `load`, `exchange`, compare-exchange variants, optional wait/notify, fetch operations, and optional `fetch_min`/`fetch_max`.
- `template<typename _PTp> struct __atomic_base<_PTp*>`
  - Pointer-specialized atomic base using scaled pointer arithmetic for increment/decrement and fetch-add/sub behavior.
- Internal floating-point and reference support:
  - `__atomic_float`, `__atomic_ref_base`, and `__atomic_ref` specializations for plain, const, floating, and pointer cases.

## Control flow
- The file mixes compile-time gating with very small runtime wrappers over compiler builtins.
- `atomic_flag::clear` and `__atomic_base::store/load` validate memory-order arguments with assertions before calling GCC atomic builtins.
- Compare-exchange functions compute or validate failure memory order, then forward to `__atomic_compare_exchange_n`.
- `is_lock_free()` uses `__atomic_is_lock_free` with a fake minimally aligned address to query the target's lock-free guarantees.
- Optional wait/notify APIs delegate to `std::__atomic_wait_address_v` and `std::__atomic_notify_address` from `atomic_wait.h`.
- Many operators are convenience wrappers over fetch/add/sub/and/or/xor builtins.
- For newer functionality such as `fetch_min` and `fetch_max`, calls are routed through internal `__atomic_impl` helpers.

## Dependencies
- `<bits/c++config.h>` for library configuration and visibility macros.
- `<new>` for placement-new usage.
- `<bits/atomic_lockfree_defines.h>` for lock-free feature constants.
- `<bits/move.h>` for utility helpers.
- `<bits/atomic_wait.h>` in hosted C++20-and-later builds to provide waiting and notification primitives.
- `<bits/version.h>` for feature-test and availability macros.

## Integration points
- Serves as the internal backbone for the public `<atomic>` header.
- Tied directly to compiler support through GCC `__atomic_*` builtins.
- Wait/notify behavior is integrated with `atomic_wait.h` rather than being self-contained.
- `atomic_ref` support makes this header relevant not only for owned atomic objects but also for retrofitting atomic semantics onto existing storage.

## Risks
- Memory-order correctness is central; invalid combinations are only guarded by assertions, so misuse outside checked builds can still be dangerous.
- The file is highly ABI- and target-sensitive because lock-free guarantees, alignment, and builtin availability depend on platform/toolchain configuration.
- Feature density is high: integral, pointer, flag, float, and reference atomics all share one file, increasing the cost of signature drift or macro-gating mistakes.
- Wait/notify support is conditional, so consumers must tolerate substantial API variation across standards and targets.

## Test/build signals
- Major feature gates include `__cplusplus`, `_GLIBCXX_HOSTED`, `__glibcxx_atomic_wait`, `__glibcxx_atomic_flag_test`, `__glibcxx_atomic_min_max`, and `__glibcxx_atomic_value_initialization`.
- Lock-free and ABI constants such as `ATOMIC_VAR_INIT`, `ATOMIC_FLAG_INIT`, and `__GCC_ATOMIC_TEST_AND_SET_TRUEVAL` are explicit build-time signals.
- The header depends on successful instantiation against compiler-provided `__atomic_*` builtins.
- No tests are embedded here; build validation mainly comes from compiling atomic operations across supported target configurations and language modes.
