# Research: sources/linux/drivers/gpu/drm/tyr/tyr.rs

## Purpose
Acts as the Rust crate root for the Tyr DRM driver.

## Important APIs and Data Structures
Declares the kernel module metadata with name `tyr`, author, description, license, and platform driver type `TyrPlatformDriverData`. It declares local modules `driver`, `file`, `gem`, `gpu`, and `regs`.

## Control Flow
Module loading registers the platform driver described by `TyrPlatformDriverData`; module unloading follows the platform and DRM drop paths implemented in `driver.rs`.

## Dependencies
Depends on Rust kernel module support and the local driver module.

## Integration Points
Built by the local Makefile as `tyr.o`. All other Rust files in this subset are pulled into the crate from here.

## Risks
Module metadata and module declarations must remain synchronized with file names and driver types. Any compile failure in a declared module breaks the crate root.

## Test and Build Signals
Successful Rust module build and platform-driver registration are the primary signals.
