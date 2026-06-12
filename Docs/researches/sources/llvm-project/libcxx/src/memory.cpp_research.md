# Research: sources/llvm-project/libcxx/src/memory.cpp

## Purpose
This file provides out-of-line libc++ definitions for `<memory>` ABI pieces: `bad_weak_ptr`, shared pointer control-block reference-count operations, weak-lock behavior, shared-pointer support mutexes, and an ABI-compatibility definition of `std::align` for older header availability versions.

## Important APIs/data structures
The main types are `bad_weak_ptr`, `__shared_count`, `__shared_weak_count`, and `__sp_mut`. `__shared_count` tracks shared owners and calls `__on_zero_shared()` when the last shared owner is released. `__shared_weak_count` extends that with weak owners, `__release_weak()`, `lock()`, and a default `__get_deleter()` implementation. When threads are enabled, the file defines 32 static `__libcpp_mutex_t` objects and 32 `__sp_mut` wrappers selected by hashing a pointer.

## Control flow
Shared owner increments and decrements use atomic support helpers. Releasing a weak reference first checks an acquire load for the uncontended common case and directly destroys the weak control block when no other weak owner exists; otherwise it performs an atomic decrement and destroys on the last weak release. `lock()` loops while the shared count is not dead (`-1`) and uses compare-exchange to acquire a shared owner. `__get_sp_mut` maps an arbitrary pointer to one of the static mutexes via `hash<const void*>()`.

## Dependencies
The file depends on `<memory>`, `<typeinfo>`, `<__functional/hash.h>`, libc++ atomic support, and thread/mutex support when `_LIBCPP_HAS_THREADS` is enabled. It conditionally defines legacy inline functions for non-COFF targets with older header availability.

## Integration points
`std::shared_ptr`, `std::weak_ptr`, `enable_shared_from_this`, and shared pointer deleter lookup depend on these control-block operations. The static mutex array supports code paths that need stable low-overhead locking for shared pointer internals. The exported `align` compatibility symbol integrates with older dylib/header combinations.

## Risks
Reference count sentinel values and memory ordering are correctness-critical; incorrect acquire/decrement behavior can cause leaks, double-destruction, or weak pointer resurrection. The uncontended weak-release optimization is intentionally subtle. ABI conditionals must stay aligned with header availability. The pointer-hash mutex pool may become a contention point but changing its size or selection has ABI and performance implications.

## Test/build signals
Signals include shared/weak pointer lifetime tests under contention, `weak_ptr::lock()` races, deleter lookup tests, no-thread builds, threaded builds with pthread linkage comments, and ABI compatibility tests for old `std::align` and legacy shared pointer inline symbols.
