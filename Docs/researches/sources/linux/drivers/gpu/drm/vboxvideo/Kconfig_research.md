# Research: sources/linux/drivers/gpu/drm/vboxvideo/Kconfig

## Purpose
Defines the `DRM_VBOXVIDEO` kernel configuration option for the VirtualBox DRM/KMS graphics driver.

## Important APIs/Data Structures
- `config DRM_VBOXVIDEO` is a tristate option named `Virtual Box Graphics Card`.
- Selects DRM client setup, KMS helper, VRAM helper, TTM, TTM helper, and generic allocator support.

## Control Flow
- When enabled as built-in or module, the Makefile includes the vboxvideo object and the driver registers as a PCI DRM driver.

## Dependencies
- Requires DRM, X86, and PCI.
- Selected helpers provide modesetting, GEM VRAM, memory management, and guest heap allocation support.

## Integration Points
- Controls compilation of the files listed in the vboxvideo Makefile.
- The help text describes the driver as a KMS driver for VirtualBox virtual machines and recommends module builds.

## Risks
- Dependency changes can make the driver unavailable in VirtualBox guest kernels or can miss helper APIs needed by the source files.

## Test/Build Signals
- Build signal is `CONFIG_DRM_VBOXVIDEO=m` or `y` producing `vboxvideo.o`/module.
