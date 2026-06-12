# Research: sources/gcc/libgrust/rustc-lib/core/benches/hash/mod.rs

## Purpose
Module shim for the hash benchmark subtree.

## Important APIs/Data Structures
Declares `mod sip;`.

## Control Flow
Control flow is compile-time module inclusion only.

## Dependencies
Depends on `sip.rs` and the top-level bench harness.

## Integration Points
Integrates the SipHash benchmarks into `corebenches`.

## Risks
Structural only; the main risk is stale module wiring.

## Test/Build Signals
Build signals are module-resolution only.
