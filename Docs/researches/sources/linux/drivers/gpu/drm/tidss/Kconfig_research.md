# Research: sources/linux/drivers/gpu/drm/tidss/Kconfig

## Purpose
This Kconfig entry exposes the TI Keystone Display SubSystem DRM driver as `CONFIG_DRM_TIDSS`. It defines when the driver can be built and which DRM helper components it selects.

## Important APIs/data structures
- `config DRM_TIDSS` is a tristate option labeled `DRM Support for TI Keystone`.
- Dependencies require `DRM`, `OF`, and one of `ARM`, `ARM64`, or `COMPILE_TEST`.
- Selected helper symbols include `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_DISPLAY_HELPER`, `DRM_BRIDGE_CONNECTOR`, and `DRM_GEM_DMA_HELPER`.

## Control flow
Kconfig has no runtime flow. At configuration time, enabling `DRM_TIDSS` allows the Makefile to build the TIDSS driver object and pulls in the selected DRM helper libraries.

## Dependencies
The option is limited to Open Firmware platforms and ARM/ARM64 targets, with `COMPILE_TEST` allowing broader build coverage. The selected symbols indicate reliance on KMS helper code, display bridge connector support, and DMA GEM helpers.

## Integration points
This file is the build-time entry for the TIDSS driver used by TI Keystone-family SoCs: 66AK2Gx, AM65x, and J721E. It integrates with the kernel's DRM menu and the `tidss/Makefile` through `obj-$(CONFIG_DRM_TIDSS)`.

## Risks
Missing dependencies here can cause compile failures in selected objects; excessive dependencies can hide build coverage. The help text says there is "currently three" SoCs, so documentation may lag hardware support if new SoCs are added.

## Test/build signals
Configuration with `CONFIG_DRM_TIDSS=y` or `m` should compile the `tidss.o` composite driver when dependencies are met. `COMPILE_TEST` builds are useful signals that helper selections are complete.
