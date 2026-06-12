# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.ref/notify_all.pass.cpp

## Purpose
This libc++ `atomic_ref` test checks `std::atomic_ref<T>::notify_all` wakes all waiters after the referenced object changes.

## Important APIs/Data Structures
- Primary API: `atomic_ref::notify_all()` with `wait`.
- Backing storage is a real `T` object, usually aligned with `std::atomic_ref<T>::required_alignment`, then observed or modified through `std::atomic_ref<T>`.
- Type coverage comes from operation-specific templates and, where included, `atomic_helpers.h` type-list helpers.
- Commented synopsis entries in the source include: void notify_all() const noexcept;, notify_all should unblock all the threads so that the loop below won't stuck.

## Control Flow
- Template functors are instantiated over libc++ helper-provided type lists such as integral, floating, pointer, and user-defined atomic-sized types.
- Threaded wait/notify code creates waiting threads, changes the referenced object, notifies, and joins the threads after assertions.
- `main` dispatches the operation-specific test templates and returns `0` after all assertions pass.

## Dependencies
- Standard headers used here: atomic, cassert, thread, type_traits, vector.
- Test support dependencies: atomic_helpers.h, make_test_thread.h, test_macros.h.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.ref`, which covers the C++20 `std::atomic_ref` facility.
- Uses `atomic_helpers.h` type iteration so the same API contract is checked across multiple categories and sizes.
- Aligns backing objects with `std::atomic_ref<T>::required_alignment` before binding references.

## Risks
- Many cases are target-sensitive because large or 64-bit atomics may not be lock-free or may be unavailable on some configurations.
- Threaded wait/notify or memory-order coverage is skipped or unsupported when the test configuration lacks threads.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- Lit metadata in this file: UNSUPPORTED: c++03, c++11, c++14, c++17; UNSUPPORTED: no-threads; XFAIL: !has-64-bit-atomics; XFAIL: !has-1024-bit-atomics.
- Threaded checks are either guarded by TEST_HAS_NO_THREADS or disabled through lit metadata where required.
