# Research: sources/linux/rust/kernel/net.rs

## Purpose
This file is the top-level networking module for the Rust kernel crate. In the listed snapshot it only gates PHY library abstractions behind the relevant kernel configuration.

## Important APIs/data structures
The only exported item is `pub mod phy` under `#[cfg(CONFIG_RUST_PHYLIB_ABSTRACTIONS)]`. There are no local structs, traits, or functions in this file.

## Control flow
There is no runtime control flow. Compilation either exposes `kernel::net::phy` or omits it depending on the config symbol.

## Dependencies
The file depends on the Rust kernel module tree and the `CONFIG_RUST_PHYLIB_ABSTRACTIONS` cfg generated from kernel configuration.

## Integration points
`lib.rs` exposes `pub mod net` under `CONFIG_NET`; this file then conditionally exposes PHY support. Consumers such as PHY drivers access `kernel::net::phy` only when both networking and Rust PHY abstractions are configured.

## Risks
The main risk is configuration mismatch. Code that assumes `kernel::net::phy` exists must carry compatible cfg guards, or it will fail to compile when PHY abstractions are disabled.

## Test/build signals
Build signals are purely cfg-driven: `CONFIG_NET` controls whether `net.rs` is reachable from `lib.rs`, and `CONFIG_RUST_PHYLIB_ABSTRACTIONS` controls whether `phy.rs` is compiled.
