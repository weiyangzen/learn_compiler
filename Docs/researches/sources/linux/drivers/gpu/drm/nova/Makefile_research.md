# Research: sources/linux/drivers/gpu/drm/nova/Makefile

## Purpose
Declares the Rust Nova DRM driver object composition for Kbuild.

## Important APIs and Data Structures
- Build entries: `obj-$(CONFIG_DRM_NOVA) += nova.o`.
- Data shape is declarative Kbuild syntax rather than runtime C/Rust structures.

## Control Flow
- The file is declarative: Kbuild evaluates the listed object assignments and conditional lines to choose which objects enter the driver build.
- Important build lines visible here are `obj-$(CONFIG_DRM_NOVA) += nova.o`.

## Dependencies
- Configuration symbols visible here: `CONFIG_DRM_NOVA`.

## Integration Points
- Integrates with the Rust DRM subsystem as an auxiliary device driver for Nova/NVIDIA hardware.
- The driver publishes render-node ioctls and GEM object handling through Rust-for-Linux DRM abstractions.

## Risks
- The Rust driver is still a thin DRM/GEM surface; ioctl validation, object lifetime, and parent PCI conversion are the main correctness risks visible here.
- UAPI values and object handles must stay synchronized with the kernel DRM wrappers, because callers observe these ioctls directly.

## Test and Build Signals
- Build signal is that the expected objects are present in the compiled driver for the enabled configuration.
- Review signal is matching object names to the source files in this report set without introducing unrelated build coverage.
