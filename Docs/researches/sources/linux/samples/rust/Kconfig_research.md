# Research: sources/linux/samples/rust/Kconfig

## Purpose
Declare the menu and config symbols for Rust kernel samples.

## Important APIs/Data Structures
Defines `SAMPLES_RUST` and per-sample symbols such as `SAMPLE_RUST_CONFIGFS`, `SAMPLE_RUST_MINIMAL`, `SAMPLE_RUST_MISC_DEVICE`, `SAMPLE_RUST_PRINT`, driver samples, and host programs.

## Control Flow
Kconfig exposes the Rust samples menu only when `RUST` is enabled. Individual tristate or bool symbols gate build inclusion and express dependencies like `CONFIGFS_FS`, `DEBUG_FS`, `I2C=y`, `PCI`, `USB=y`, `AUXILIARY_BUS`, and `SOC_BUS`.

## Dependencies
Depends on the kernel Kconfig system and the Rust-for-Linux build infrastructure.

## Integration Points
Feeds `samples/rust/Makefile` object selection.

## Risks
Several samples require hardware or bus support at runtime despite being selectable at build time.

## Test/Build Signals
Successful signal is visible in `.config` values and corresponding objects emitted by Kbuild.
