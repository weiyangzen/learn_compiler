# Research: sources/linux/drivers/gpu/nova-core/Kconfig

## Purpose
This Kconfig entry defines the build-time option for the Nova Core GPU driver, a Rust-based NVIDIA GSP-oriented core driver intended for Turing and later GPUs.

## Important APIs and Data Structures
The file defines `config NOVA_CORE` as a tristate option. It depends on `64BIT`, `PCI`, and `RUST`, selects `AUXILIARY_BUS` and `RUST_FW_LOADER_ABSTRACTIONS`, and documents that the module name is `nova_core` when built as a module.

## Control Flow
Kconfig resolution determines whether `CONFIG_NOVA_CORE` is disabled, built-in, or built as a module. When enabled, the Makefile adds `nova_core.o`, and the driver can register its PCI driver and auxiliary device support.

## Dependencies
The dependency set reflects the codebase: PCI probing, Rust kernel support, firmware loading abstractions, and auxiliary bus registration are all used by the Nova Core implementation.

## Integration Points
This option connects the source directory to the Linux kernel configuration system. Downstream build scripts, module autoloading, and distribution configs use it to decide whether Nova Core is available.

## Risks
The option defaults to `n` and help text says the driver may not be functional, so accidental production enablement is less likely. Missing selects or dependencies would appear as compile failures in Rust, PCI, auxiliary bus, or firmware APIs. Broader GPU generation support may require future Kconfig constraints or feature options.

## Test/Build Signals
Build signals are `CONFIG_NOVA_CORE=m` producing `nova_core.ko` and `CONFIG_NOVA_CORE=y` linking the object built-in. Configuration tests should verify the option is hidden when Rust or PCI support is unavailable.
