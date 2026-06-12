# Research: sources/gcc/libgrust/rustc-lib/core/src/ffi.rs

## Purpose
This module provides core FFI support types: the canonical `c_void` representation and Rust-side `va_list` abstractions for C variadics across multiple target ABIs. It bridges compiler intrinsics, platform layout rules, and safe-ish wrapper methods for variadic argument access.

## Important APIs/data structures
- `pub enum c_void`: `repr(u8)` opaque stand-in for C `void*`.
- Target-specific `#[lang = "va_list"] pub struct VaListImpl<'f>` definitions for:
  - transparent pointer-based layouts on many targets/windows/wasm
  - AArch64 ABI layout
  - PowerPC ABI layout
  - x86_64 SysV ABI layout
- `pub struct VaList<'a, 'f: 'a>`: wrapper exposing ABI-compatible access.
- `VaListImpl::as_va_list`, `arg<T>()`, `with_copy<F, R>()`.
- Sealed `VaArgSafe` trait and macro-generated impls for approved scalar/pointer argument types.
- Intrinsics:
  - `va_end`
  - `va_copy`
  - `va_arg`

## Control flow
- Target `cfg` selects the concrete `VaListImpl` layout and whether `VaList` stores an owned copy or mutable reference.
- `as_va_list` constructs the wrapper in the representation appropriate for the target ABI.
- `arg<T>` is `unsafe` and forwards directly to the `va_arg` intrinsic.
- `with_copy` clones the current argument list, invokes a closure with a temporary `VaList`, then calls `va_end` on the copy.
- `Clone for VaListImpl` uses `MaybeUninit`, `va_copy`, and `assume_init`.
- `Drop for VaListImpl` intentionally does nothing because calling `va_end` in `drop` would violate the same-function requirement described in the comment.

## Dependencies
- Uses `crate::fmt` for `Debug`.
- Uses `crate::marker::PhantomData` to encode lifetimes/invariance.
- Uses `crate::ops::{Deref, DerefMut}` for wrapper ergonomics.
- Uses `crate::mem::MaybeUninit` in cloning.
- Relies on rust intrinsics and target-specific ABI layout assumptions.

## Integration points
- `c_void` is the baseline pointer-opaque type used by other FFI APIs.
- `VaListImpl` is tagged with the `va_list` lang item, so compiler lowering of C variadics depends on these definitions.
- `VaArgSafe` constrains which Rust types can be extracted from a variadic list, shielding public APIs from unsound external impls.
- The module sits at the intersection of compiler ABI knowledge and library wrappers.

## Risks
- Variadic ABI handling is inherently target-sensitive; a layout mistake would be immediate UB.
- `arg<T>` and `with_copy` are unsafe because caller-side C variadic contracts must hold.
- `Drop` intentionally omits `va_end`; misuse outside the documented intrinsic patterns could leak platform-specific cleanup requirements if LLVM semantics ever change.
- The public/private sealed-trait workaround is explicitly called out as imperfect until language support improves.

## Test/build signals
- Heavy `#[cfg]` partitioning indicates multi-target build validation is essential.
- Most variadic support is unstable under `c_variadic`, showing the API is intentionally gated.
- Inline comments document LLVM/C semantic constraints, signaling that ABI conformance tests matter more here than ordinary unit tests.
