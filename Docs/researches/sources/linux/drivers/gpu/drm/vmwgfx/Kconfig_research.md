# Research: sources/linux/drivers/gpu/drm/vmwgfx/Kconfig

## Purpose
This Kconfig file defines the build options for the VMware virtual GPU DRM driver and its optional MKS guest statistics instrumentation.

## Important APIs/data structures
- `config DRM_VMWGFX` is a tristate option for the VMware SVGA2 virtual GPU DRM/KMS driver.
- It depends on `DRM`, `PCI`, and either `(X86 && HYPERVISOR_GUEST)` or `ARM64`.
- It selects `DRM_CLIENT_SELECTION`, `DRM_TTM`, `DRM_TTM_HELPER`, `MAPPING_DIRTY_HELPERS`, and transitional `DRM_KMS_HELPER`.
- `config DRM_VMWGFX_MKSSTATS` is a bool option gated by `DRM_VMWGFX` and `X86`.

## Control flow
Kconfig controls symbol visibility and selected dependencies. Enabling `DRM_VMWGFX` permits the Makefile to build `vmwgfx.o`; enabling `DRM_VMWGFX_MKSSTATS` compiles the driver with default mksGuestStats instrumentation behavior.

## Dependencies
The driver requires PCI device discovery, DRM core, TTM memory management, dirty mapping helpers, KMS helpers, and a supported guest architecture/hypervisor combination.

## Integration points
`obj-$(CONFIG_DRM_VMWGFX)` in the Makefile consumes this symbol. The optional stats symbol integrates with vmwgfx instrumentation code that uses MKS guest stat types from device include headers.

## Risks
The architecture dependency permits ARM64 without the explicit `HYPERVISOR_GUEST` gate used for X86, so platform availability is controlled elsewhere. `DRM_KMS_HELPER` is selected only for transitional CRTC initialization and should be revisited when the driver owns primary plane setup.

## Test/build signals
Expected build signals are `CONFIG_DRM_VMWGFX=m` producing `vmwgfx.ko` or `=y` linking it built-in. `DRM_VMWGFX_MKSSTATS` should only be visible on X86 with vmwgfx enabled.
