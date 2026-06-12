# Research: sources/gcc/libstdc++-v3/include/tr1/shared_ptr.h

## Purpose
This internal TR1 header implements `shared_ptr`, `weak_ptr`, and `enable_shared_from_this`, including the reference-count control block, lock-policy-dependent synchronization, pointer casts, and deleter support.

## Important APIs/data structures
- `bad_weak_ptr` and `__throw_bad_weak_ptr()`.
- `_Mutex_base<_Lp>` and `_Sp_counted_base<_Lp>`: control-block base classes parameterized by `_S_single`, `_S_mutex`, or `_S_atomic`.
- `_Sp_counted_base_impl<_Ptr, _Deleter, _Lp>`: stores the managed pointer and custom deleter.
- `__shared_count` and `__weak_count`: small RAII handles around control blocks.
- `__shared_ptr`, `__weak_ptr`, and their public wrappers `shared_ptr`, `weak_ptr`.
- `__enable_shared_from_this` and `enable_shared_from_this`.
- Helper APIs: `swap`, `static_pointer_cast`, `const_pointer_cast`, `dynamic_pointer_cast`, `get_deleter`.

## Control flow
- Constructing a `shared_ptr` creates a control block with initial shared and weak counts set to one, then optionally wires `enable_shared_from_this`.
- `_M_release()` decrements the shared count, calls `_M_dispose()` when it reaches zero, inserts a barrier when needed, then drops the implicit weak reference and destroys the control block if that count also reaches zero.
- `_M_add_ref_lock()` has separate single-threaded, mutex-based, and atomic implementations; all throw `bad_weak_ptr` when trying to promote an expired weak reference.
- `__shared_count(const __weak_count&)` is the central weak-to-shared promotion path.
- `__weak_ptr::lock()` and `weak_ptr::lock()` first check `expired()` and then attempt promotion, with try/catch fallback under `__GTHREADS` to handle races.
- `dynamic_pointer_cast` preserves ownership on success and resets the control block on cast failure to avoid double deletion.

## Dependencies
- Relies on GNU lock policy and atomic helpers from `__gnu_cxx`.
- Uses RTTI optionally for `get_deleter`.
- Depends on C++ exception machinery, pointer conversion concepts, `std::less`, and `std::exception`.

## Integration points
- This file backs the TR1 smart-pointer API exposed through `tr1/memory`.
- `enable_shared_from_this` integrates through friend helper functions that inject a weak self-reference during shared-pointer construction.
- Public `shared_ptr` and `weak_ptr` are thin forwarding wrappers over the internal lock-policy-aware implementations.

## Risks
- Reference counting and synchronization are correctness-critical; mistakes would cause leaks, premature deletion, or use-after-free.
- Weak-pointer conversion intentionally avoids directly copying `_M_ptr` from another weak pointer because of multithreaded invalidation risks.
- Deprecated `auto_ptr` paths remain in the file and widen compatibility surface and maintenance burden.

## Test/build signals
- The file contains detailed comments around race behavior, memory barriers, and double-delete hazards, signaling areas that need concurrency-focused tests.
- Conditional compilation for RTTI, threads, and deprecated language modes means configuration-matrix coverage matters.
- No local build rules exist; validation comes through TR1 memory/smart-pointer tests and broader libstdc++ builds.
