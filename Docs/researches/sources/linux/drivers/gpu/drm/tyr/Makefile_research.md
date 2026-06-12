# Research: sources/linux/drivers/gpu/drm/tyr/Makefile

## Purpose
Defines the build hook for the Rust Tyr DRM driver.

## Important APIs and Data Structures
The only rule is `obj-$(CONFIG_DRM_TYR) += tyr.o`, which asks Kbuild to compile/link the Rust crate entry into the kernel object when enabled.

## Control Flow
Kbuild evaluates `CONFIG_DRM_TYR`; when enabled, it builds `tyr.rs` as the crate root and includes the modules declared from that file.

## Dependencies
Depends on the Kbuild Rust integration and the `DRM_TYR` Kconfig symbol.

## Integration Points
Pairs with `tyr.rs`, which declares the Rust modules `driver`, `file`, `gem`, `gpu`, and `regs`.

## Risks
Any module declared from `tyr.rs` but missing or uncompilable breaks this single build target.

## Test and Build Signals
Successful compilation of `tyr.o` with `CONFIG_DRM_TYR=y` or `m` is the primary signal.
