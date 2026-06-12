# Research: sources/linux/rust/uapi/uapi_helper.h

## Purpose
Collects the C UAPI headers that feed bindgen for the Rust `uapi` crate.

## Important APIs/Data Structures
The file has no local APIs; it includes `asm-generic/ioctl.h`, DRM headers, Android binder, mdio, mii, and ethtool UAPI headers.

## Control Flow
No runtime flow. Bindgen preprocesses this header to discover the selected public C ABI surface.

## Dependencies
Depends on installed/generated kernel UAPI headers under `uapi/`. The comment says the list should be alphabetically sorted, though the current includes place `linux/ethtool.h` after mii.

## Integration Points
The Rust build uses this header as the authoritative input for generated Rust UAPI bindings consumed by `rust/uapi/lib.rs`.

## Risks
Adding headers expands the Rust ABI surface and can introduce bindgen conflicts, blocklisted types, or new lint noise. Header order can affect macro visibility and generated output stability.

## Test/Build Signals
Successful bindgen generation and Rust crate compilation are the key signals. Changes should be checked by rebuilding `rust/uapi/uapi_generated.rs` and compiling Rust consumers.
