# Research: sources/linux/drivers/block/rnull/Kconfig

## Purpose
This Kconfig entry exposes the Rust null block driver as an experimental block-device option and documents its configfs-based provisioning model.

## Important APIs/Data Structures
- Defines `CONFIG_BLK_DEV_RUST_NULL` as a `tristate`.
- Depends on `RUST` and `CONFIGFS_FS`, which matches the implementation’s use of Rust-for-Linux block abstractions and configfs configuration groups.
- The help text states that the driver creates virtual block devices with configurable options, mirroring classic `null_blk` behavior.

## Control Flow
There is no runtime control flow. At configuration time this symbol decides whether the Rust module is built in, built as a module, or omitted.

## Dependencies
Hard dependencies are the Rust kernel language support and configfs support. Downstream build integration also depends on the adjacent `Makefile`.

## Integration Points
Enables compilation of `rnull.rs` and `configfs.rs` into `rnull_mod.o`. The configfs dependency is a direct signal that device lifecycle is controlled through configfs attributes rather than module parameters.

## Risks
The entry is marked experimental, which suggests interface churn and weaker compatibility expectations. The help text contains a small typo (`virutal`), but that is cosmetic.

## Test/Build Signals
The main build signal is whether `CONFIG_BLK_DEV_RUST_NULL` selects the Rust object. There are no test hooks here; validation is by successful kernel configuration and module build/load.
