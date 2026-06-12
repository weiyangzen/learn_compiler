# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/Kconfig

## Purpose

This Kconfig fragment defines the AMDGPU DRM driver and selected AMDGPU feature toggles. It also sources related AMD subcomponent Kconfig files, including ACP, display, and KFD.

## Important APIs/Data Structures

`CONFIG_DRM_AMDGPU` is a tristate option for recent AMD Radeon graphics cards. It depends on `DRM && PCI` and not `UML`, and selects firmware loading, DRM client support, display helpers, KMS helpers, scheduler, TTM, power supply, hwmon, I2C, CRC16, backlight, interval tree, DRM buddy, suballocator, DRM exec, and panel backlight quirks. ACPI-related selects bring in input, ACPI video, x86 platform devices, and ACPI WMI as needed.

Additional symbols include `DRM_AMDGPU_SI`, `DRM_AMDGPU_CIK`, `DRM_AMDGPU_USERPTR`, `DRM_AMD_ISP`, `DRM_AMDGPU_WERROR`, and `GCOV_PROFILE_AMDGPU`.

## Control Flow

Enabling `DRM_AMDGPU` enables the AMDGPU driver build through the DRM Makefile. Optional generation-specific support for SI and CIK is controlled by bools. Userptr write support selects HMM mirror and MMU notifier support. ISP and ACP support are separate subfeatures. Warning-as-error and GCOV instrumentation alter build flags or instrumentation when selected. The file ends by sourcing ACP, display, and KFD Kconfig fragments.

## Dependencies

Dependencies include DRM, PCI, firmware loader, DRM helper subsystems, scheduler, TTM, power-management and hardware-monitoring facilities, I2C, backlight, interval tree, DRM memory helpers, ACPI and x86 platform support when relevant, HMM/MMU notifier for userptr, MFD and PM domains for subcomponents, `EXPERT`, `COMPILE_TEST`, and `GCOV_KERNEL`.

## Integration Points

The DRM Makefile descends into `amd/amdgpu/` and `amd/amdxcp/` when `CONFIG_DRM_AMDGPU` is enabled. `DRM_AMDGPU` also gates the ACP menu in `amd/acp/Kconfig`; `DRM_AMD_ACP` wires ACP hardware support into AMDGPU. `DRM_BUDDY` selection pulls in DRM and generic GPU buddy allocation support.

## Risks

The select list is broad; changes can pull in large subsystems or create hidden dependency problems. Legacy SI/CIK support overlaps with radeon and relies on module parameters to choose drivers. `DRM_AMDGPU_WERROR` can make local warnings fatal. GCOV profiling increases module size and runtime overhead. Userptr support depends on memory-management features that may not be available on all configurations.

## Test/Build Signals

Build signals include `amdgpu` module or built-in objects when `CONFIG_DRM_AMDGPU` is enabled, selected DRM helper objects, and ACP subcomponent visibility. Runtime signals include PCI probe of supported AMD GPUs, correct SI/CIK driver selection through module parameters, userptr path availability when enabled, and optional GCOV data under debugfs when profiling is selected.
