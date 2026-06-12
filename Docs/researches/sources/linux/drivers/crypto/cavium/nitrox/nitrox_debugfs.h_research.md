# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_debugfs.h

## Purpose
- Declares the optional Nitrox debugfs hooks and provides no-op fallbacks when debugfs support is disabled.

## Important APIs/Data Structures
- Under `CONFIG_DEBUG_FS`, exports `nitrox_debugfs_init()` and `nitrox_debugfs_exit()`.
- Otherwise provides empty inline stubs with identical signatures.

## Control Flow
- Compile-time control flow only: callers can invoke debugfs hooks unconditionally and rely on Kconfig to select the real or stub implementation.

## Dependencies
- Includes `nitrox_dev.h` for `struct nitrox_device`.

## Integration Points
- Used by Nitrox lifecycle code to keep debugfs support conditional without scattering `#ifdef`s.

## Risks
- None in isolation; the main concern is that callers may assume debugfs side effects exist even when they compile to no-ops.

## Test/Build Signals
- Build signal: code including this header should compile cleanly in both debugfs-enabled and debugfs-disabled builds.
- Runtime signal: behavior differences are binary and configuration-driven.
