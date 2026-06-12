# Research: sources/linux/rust/bindings/lib.rs

## Purpose
This crate imports and re-exports bindgen output for kernel C APIs. It is intentionally a low-level raw bindings crate that other Rust kernel abstractions build on, rather than a stable direct API for drivers.

## Important APIs/Data Structures
The `bindings_raw` module includes `bindings_generated.rs`, provides manual kernel typedefs for `__kernel_size_t`, `__kernel_ssize_t`, and `__kernel_ptrdiff_t`, and implements `Zeroable` for bindgen bitfield storage. The `bindings_helper` module includes helper function bindings from `bindings_helpers_generated.rs`. The crate publicly re-exports `bindings_raw::*` and defines `compat_ptr_ioctl` as an optional function pointer depending on `CONFIG_COMPAT`.

## Control Flow
At compile time, the crate includes generated Rust files from `OBJTREE`. Name resolution prefers direct bindgen-exposed symbols when both raw C and helper wrappers exist. At runtime there is no active control loop; callers invoke re-exported unsafe C ABI functions and constants.

## Dependencies
It depends on generated files produced by the Makefile, the `ffi` crate for C primitive types, `pin_init` traits for zeroability integration, Rust feature `cfi_encoding`, and kernel configuration cfgs emitted into the Rust build.

## Integration Points
This is compiled as `bindings.o` and linked before the higher-level `kernel` crate. Rust kernel modules should normally consume safe wrappers in `kernel`, but generic and inline code may still cause symbols from this crate or helper bindings to need exported linkage.

## Risks
The crate exposes raw unsafe ABI, so direct users can bypass lifetime, locking, and error-handling invariants. It also depends on generated files being in sync with the current kernel configuration and C compiler flags. The `compat_ptr_ioctl` option is cfg-sensitive; users must handle `None` on non-compat builds.

## Test/Build Signals
Successful `bindings.o` compilation proves the generated files, helper imports, and cfg set are coherent. Additional signals are Rust crate builds that link `--extern bindings`, bindgen regeneration, and compile failures when generated C names change.
