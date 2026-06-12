# Research: sources/linux/drivers/block/rnull/Makefile

## Purpose
This makefile wires the Rust null block driver into the kernel build when `CONFIG_BLK_DEV_RUST_NULL` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_BLK_DEV_RUST_NULL) += rnull_mod.o` declares the composite output object.
- `rnull_mod-y := rnull.o` makes `rnull.rs` the compiled object contributing to that module target.

## Control Flow
There is no runtime logic. The file controls only Kbuild composition: if the config symbol is off nothing is built; otherwise the Rust object is linked into `rnull_mod`.

## Dependencies
Depends on the Kconfig symbol defined beside it and on the Rust build plumbing in the kernel tree that can compile `rnull.rs` and its internal `mod configfs;` dependency.

## Integration Points
This file is the bridge between configuration (`Kconfig`) and implementation (`rnull.rs`). The Rust module name in `module!` is `rnull_mod`, matching the build target name here.

## Risks
The makefile is intentionally minimal, so most failure modes show up as naming mismatches between the module target and Rust sources. If more Rust source files need separate compilation units later, this file will need expansion.

## Test/Build Signals
Its only real signal is build-system behavior: successful resolution of `rnull_mod.o` when the config symbol is enabled and omission when disabled.
