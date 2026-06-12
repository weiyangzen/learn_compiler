# Research: sources/linux/rust/uapi/lib.rs

## Purpose
Defines the Rust `uapi` no-std crate that exposes bindgen-generated Linux userspace API bindings to Rust kernel code.

## Important APIs/Data Structures
The crate manually defines bindgen-blocklisted aliases `__kernel_size_t`, `__kernel_ssize_t`, and `__kernel_ptrdiff_t`, imports `pin_init::MaybeZeroable`, and includes generated bindings from `$OBJTREE/rust/uapi/uapi_generated.rs`.

## Control Flow
There is no runtime control flow. Compilation configures lint allowances, enables `cfi_encoding`, defines manual aliases, imports required traits, then `include!`s generated bindings.

## Dependencies
Depends on the Rust kernel build setting `OBJTREE`, bindgen output generated from the helper header, `pin_init`, `core`/`no_std`, and optional `CONFIG_RUSTC_HAS_UNNECESSARY_TRANSMUTES` cfg for lint suppression.

## Integration Points
Rust drivers use this crate for constants, structs, and ioctl definitions shared with userspace. The crate integrates with the Linux kernel Rust build system and generated UAPI binding pipeline.

## Risks
Missing or stale `uapi_generated.rs` breaks compilation. Bindgen output may expose many non-idiomatic names, hence broad lint allowances. Type alias correctness matters for ABI compatibility.

## Test/Build Signals
Primary signal is a successful kernel Rust build with generated UAPI bindings available. ABI-sensitive tests should compile consumers of binder, DRM, mdio, mii, ethtool, and ioctl bindings.
