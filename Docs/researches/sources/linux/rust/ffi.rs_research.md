# Research: sources/linux/rust/ffi.rs

## Purpose
This crate defines the Rust-side C primitive type aliases used by kernel Rust FFI. It intentionally customizes mappings where the kernel C ABI differs from Rust `core::ffi` defaults.

## Important APIs/Data Structures
The `alias!` macro declares aliases for `c_char`, signed and unsigned integer types, long types, and long long types, while asserting size compatibility with `core::ffi`. It re-exports `core::ffi::c_void` and `core::ffi::CStr`.

## Control Flow
There is no runtime control flow. Compile-time assertions validate that each alias has the expected size against Rust's `core::ffi` representation.

## Dependencies
It depends only on `core` in a `#![no_std]` crate. It is compiled as `ffi.o` before bindings and higher-level Rust crates.

## Integration Points
Bindgen output uses this crate as its `--ctypes-prefix ffi`, so raw generated C function signatures and structs refer to these aliases. Higher-level Rust kernel APIs also use `CStr` and C integer aliases for ABI boundaries.

## Risks
Incorrect alias mapping would corrupt ABI calls. The notable intentional deviation is `c_char = u8`, matching the kernel's `-funsigned-char` use rather than platform-default Rust behavior. Architecture changes must preserve the compile-time size checks and validate signedness-sensitive APIs.

## Test/Build Signals
Successful `ffi.o` compilation and downstream bindgen crate compilation confirm the aliases are accepted. ABI-sensitive tests are indirect: C/Rust calls through generated bindings must pass correct integer widths and signedness.
