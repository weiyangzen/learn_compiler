# Research: sources/linux/drivers/gpu/drm/qxl/Kconfig

## Purpose
This Kconfig entry defines the build-time option for the QXL virtual GPU DRM driver used with Spice virtualization desktop integration.

## Important APIs/data structures
- `config DRM_QXL` is a tristate option named `QXL virtual GPU`.
- It depends on `DRM`, `PCI`, and `HAS_IOPORT`.
- It selects DRM client selection, KMS helper support, TTM, TTM helper support, DRM exec, and CRC32.

## Control flow
Kconfig control flow is dependency resolution. The option is visible only when DRM, PCI, and I/O port support are available. Enabling it pulls in the helper subsystems required by the C implementation files.

## Dependencies
The C driver relies on PCI probing, port I/O notifications, TTM buffer management, DRM KMS helpers, DRM exec reservation handling, and CRC32 for validating client monitor configuration data.

## Integration points
The Makefile builds `qxl.o` when `CONFIG_DRM_QXL` is enabled. The selected helper symbols match direct usage in the listed QXL sources, including TTM memory managers, DRM client setup, and CRC validation in display code.

## Risks
The help text warns not to enable the driver unless the distribution ships a matching X.org QXL driver that can handle kernel modesetting. A configuration without userspace support can build cleanly but provide a poor runtime experience.

## Test/build signals
Expected build signal is `CONFIG_DRM_QXL=m` or `y` producing the `qxl` module or built-in object. Dependency failures appear as the option being hidden or helper symbols unavailable during compile.
