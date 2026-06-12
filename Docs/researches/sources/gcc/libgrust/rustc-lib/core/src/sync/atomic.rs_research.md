# Research: sources/gcc/libgrust/rustc-lib/core/src/sync/atomic.rs

## Purpose
This file implements `core::sync::atomic`, the low-level atomic primitive layer for libcore. It defines the public atomic types, the memory-ordering enum, fence APIs, and the internal helpers/macros that map Rust atomic operations onto compiler intrinsics while preserving target-specific availability constraints.

## Important APIs/Data Structures
- `pub enum Ordering { Relaxed, Release, Acquire, AcqRel, SeqCst }` is the central memory-order contract shared by all operations.
- `AtomicBool` stores a `u8` inside `UnsafeCell<u8>` and exposes `new`, `get_mut`, `from_mut`, `into_inner`, `load`, `store`, `swap`, `compare_and_swap`, `compare_exchange`, `compare_exchange_weak`, bitwise fetch ops, and `fetch_update`.
- `AtomicPtr<T>` stores `UnsafeCell<*mut T>` and mirrors the bool API with pointer-typed loads, stores, swaps, CAS variants, and `fetch_update`.
- `atomic_int!` is the main code generator for integer atomics. It expands to `AtomicI8/U8/I16/U16/I32/U32/I64/U64/I128/U128/Isize/Usize` with shared method bodies and per-type stability/cfg metadata.
- `atomic_int_ptr_sized!` instantiates pointer-width-specific `AtomicIsize` and `AtomicUsize`.
- Internal helpers such as `atomic_store`, `atomic_load`, `atomic_swap`, compare-exchange wrappers, arithmetic/bitwise wrappers, `strongest_failure_ordering`, `fence`, and `compiler_fence` normalize `Ordering` handling before calling `crate::intrinsics`.

## Control Flow
- Public methods are mostly thin wrappers: validate or specialize order semantics by pattern matching, then call an unsafe helper or intrinsic on the `UnsafeCell` pointer.
- `compare_and_swap` is implemented in terms of `compare_exchange(..., strongest_failure_ordering(order))`, then discards the `Result` shape by returning either previous value.
- `fetch_update` for bool, pointer, and integer atomics uses a retry loop: load current value, run the caller closure, attempt `compare_exchange_weak`, and repeat on contention until success or `None`.
- Macro expansion is the dominant construction flow. The integer family is not handwritten; the file emits families of nearly identical impls gated by `target_has_atomic*` cfgs.
- `fence` and `compiler_fence` switch on `Ordering`; invalid `Relaxed` fences panic while valid orderings dispatch to the matching intrinsic barrier.

## Dependencies
- Uses `crate::cell::UnsafeCell` for interior mutability.
- Uses `crate::intrinsics` for all actual atomic loads/stores/RMW/barrier operations.
- Uses `crate::fmt` for debug impls and `crate::hint::spin_loop` for `spin_loop_hint`.
- Relies heavily on target cfgs such as `target_has_atomic_load_store`, `target_has_atomic`, `target_has_atomic_equal_alignment`, and `target_pointer_width`.

## Integration Points
- Re-exported by [mod.rs](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/src/sync/mod.rs), making this the substantive implementation behind `core::sync::atomic`.
- Forms the substrate used by higher-level concurrency types in `alloc`/`std`, including reference counting and synchronization primitives.
- The intrinsics contract ties this file directly to compiler/backend support; target feature availability determines which public atomic types compile in.
- The `from_mut`/`as_mut_ptr` APIs are explicit bridges to FFI and raw-pointer based integrations.

## Risks
- Ordering misuse is intentionally trapped in some cases: acquire store, release load, and relaxed fence are runtime panics in helper functions.
- Safety depends on raw intrinsic correctness and on callers respecting aliasing/data-race rules around `as_mut_ptr` and custom FFI operations.
- Portability is non-uniform. Many APIs are cfg-gated, so downstream code can accidentally assume atomics exist on targets where they do not.
- `compare_exchange_weak` may fail spuriously; code using it incorrectly without a retry loop can be subtly broken.
- Integer fetch ops are wrapping by design; consumers expecting checked arithmetic would be wrong.

## Test/Build Signals
- The file carries extensive doctest examples on nearly every public API, which act as usage-level signals even without inline unit tests.
- Stability and const-stability attributes indicate long-lived standard-library surface area and feature-gated newer additions such as `atomic_from_mut`, `atomic_mut_ptr`, and 128-bit integer atomics.
- Successful compilation depends on backend support for the referenced intrinsics and the target cfg matrix, making target-specific build coverage important.
