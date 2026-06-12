# Research: sources/llvm-project/libcxx/test/libcxx/atomics/atomics.ref/assert.store.pass.cpp

## Purpose
Verifies runtime hardening for invalid `std::atomic_ref<T>::store` memory-order arguments.

## Important APIs/Data Structures
Uses `std::atomic_ref<T>::store`, `std::memory_order`, `TestEachAtomicType`, and `TEST_LIBCPP_ASSERT_FAILURE`.

## Control Flow
For each atomic type, the functor performs one valid `store` using `relaxed` ordering, then runs invalid cases for consume, acquire, and acq_rel and expects assertion failures.

## Dependencies
Includes `<atomic>`, `atomic_helpers.h`, and `check_assertion.h`; requires C++20, Unix assertion support, and hardening modes other than none/fast.

## Integration Points
Connects the public `atomic_ref` store overload to libc++ precondition enforcement for memory-order legality.

## Risks
Hardening-mode and diagnostic-string changes can break the test. It checks rejected orders but does not validate memory synchronization behavior.

## Test/Build Signals
Pass criteria are no assertion for the valid order and assertion failures with the invalid `store` memory-order message for each invalid order.
