# Research: sources/linux/samples/rust/hostprogs/Makefile

## Purpose
Build the Rust host program sample named `single`.

## Important APIs/Data Structures
Uses `hostprogs-always-y := single` and `single-rust := y` to tell Kbuild that the host program is Rust.

## Control Flow
When the parent descends into `hostprogs`, Kbuild compiles `single.rs` and its sibling modules.

## Dependencies
Requires host Rust compiler support through the kernel build system.

## Integration Points
Demonstrates non-kernel Rust host program building in the samples tree.

## Risks
Only the main target is declared; module discovery relies on Rust source `mod` declarations.

## Test/Build Signals
Successful build produces a host executable named `single`.
