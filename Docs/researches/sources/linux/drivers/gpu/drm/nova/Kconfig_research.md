# Research: sources/linux/drivers/gpu/drm/nova/Kconfig

## Purpose
Defines the NOVA_DRM Rust DRM driver configuration symbol and its kernel feature dependencies.

## Important APIs and Data Structures
- Kconfig symbols/options: `DRM_NOVA`.
- Data shape is dependency/select/default metadata that controls driver visibility and object compilation.

## Control Flow
- The file contributes configuration prompts and dependency expressions; enabling the symbols controls whether the related DRM code is compiled.
- Symbols visible in this file include `DRM_NOVA`.

## Dependencies
- Configuration symbols visible here: `DRM_NOVA`.

## Integration Points
- Integrates with the Rust DRM subsystem as an auxiliary device driver for Nova/NVIDIA hardware.
- The driver publishes render-node ioctls and GEM object handling through Rust-for-Linux DRM abstractions.

## Risks
- The Rust driver is still a thin DRM/GEM surface; ioctl validation, object lifetime, and parent PCI conversion are the main correctness risks visible here.
- UAPI values and object handles must stay synchronized with the kernel DRM wrappers, because callers observe these ioctls directly.

## Test and Build Signals
- Build signal is successful configuration resolution with the declared dependencies and selected symbols.
- Runtime signal depends on the selected driver probing only when its platform/device dependencies are present.
