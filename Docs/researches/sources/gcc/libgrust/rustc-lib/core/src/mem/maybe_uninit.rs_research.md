# Research: sources/gcc/libgrust/rustc-lib/core/src/mem/maybe_uninit.rs

## Purpose
`maybe_uninit.rs` provides `MaybeUninit<T>`, the core unsafe abstraction for memory that may not yet satisfy `T`’s initialization invariants. It replaces older `mem::uninitialized` patterns with an API that explicitly separates allocation/storage from initialization.

## Important APIs/Data Structures
- `#[repr(transparent)] pub union MaybeUninit<T> { uninit: (), value: ManuallyDrop<T> }`
- Constructors: `new`, `uninit`, `uninit_array`, `zeroed`.
- Write/access helpers: `write`, `as_ptr`, `as_mut_ptr`.
- Unsafe extraction/access: `assume_init`, `assume_init_read`, `assume_init_drop`, `assume_init_ref`, `assume_init_mut`.
- Slice helpers: `slice_assume_init_ref`, `slice_assume_init_mut`, `slice_as_ptr`, `slice_as_mut_ptr`.
- `Debug` intentionally prints the type name only, never contents.

## Control Flow
- Initialization usually starts with `uninit()` or `zeroed()`, then proceeds through raw pointer writes or `write`.
- `write` overwrites without dropping prior contents, then immediately upgrades to `&mut T` via `assume_init_mut`.
- `assume_init*` paths guard with `intrinsics::assert_inhabited::<T>()`, then reinterpret the union’s initialized arm.
- Pointer/slice helpers rely on layout equivalence between `MaybeUninit<T>` and `T`, but they never prove initialization themselves; callers must uphold that invariant.

## Dependencies
- `crate::mem::ManuallyDrop` for storing initialized values without automatic destruction.
- `crate::intrinsics` for inhabitance assertions.
- `crate::ptr` for dropping in place.
- `crate::any::type_name` and `crate::fmt` for debugging.

## Integration Points
- Re-exported by `core::mem`.
- Used across low-level initialization paths: out-pointers, array builders, FFI buffers, and manual construction of large values.
- `mem::zeroed` and deprecated `mem::uninitialized` are defined in terms of `MaybeUninit`.

## Risks
- Calling any `assume_init*` API before full initialization is immediate UB.
- `zeroed()` is only valid when the all-zero bit pattern is valid for `T`.
- `assume_init_read` can duplicate ownership and cause double frees for non-`Copy` values.
- `assume_init_mut` and `assume_init_ref` cannot be used for gradual field-by-field initialization because forming references to uninitialized fields is itself UB.
- `MaybeUninit<T>` has the same size/alignment/ABI as `T`, but enclosing generic types may still change layout and niche optimization behavior.

## Test/Build Signals
- Extensive doc examples cover correct and incorrect usage.
- Several APIs are still unstable: `maybe_uninit_extra`, `maybe_uninit_ref`, `maybe_uninit_slice`, `maybe_uninit_uninit_array`.
- `#[lang = "maybe_uninit"]` shows direct compiler/runtime relevance.
- Safety is validated mainly through docs, compile-time attributes, and broader runtime tests rather than local unit tests.
