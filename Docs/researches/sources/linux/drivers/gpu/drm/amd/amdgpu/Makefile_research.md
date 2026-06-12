# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/Makefile

## Purpose
This Makefile defines how the AMDGPU DRM kernel module is compiled. It sets include paths for AMD shared headers, display code, power management, ACP audio, AMDKFD, and RAS, then assembles the large `amdgpu-y` object list that becomes `amdgpu.o` when `CONFIG_DRM_AMDGPU` is enabled.

## Important APIs/Data Structures
- `amdgpu-y` is the central object aggregation variable for the built-in module object.
- `ccflags-y` adds include roots for ASIC register headers, AMDGPU, PM, ACP, display, AMDKFD, and RAS manager code.
- `subdir-ccflags-y` suppresses selected DRM subsystem warnings and optionally promotes warnings to errors under `CONFIG_DRM_AMDGPU_WERROR`.
- Conditional object variables include `amdgpu-$(CONFIG_PROC_FS)`, `amdgpu-$(CONFIG_PERF_EVENTS)`, `amdgpu-$(CONFIG_ACPI)`, `amdgpu-$(CONFIG_COMPAT)`, and feature blocks guarded by `ifneq`.
- External sub-Makefiles contribute `AMDKFD_FILES`, `AMD_ACP_FILES`, `AMD_POWERPLAY_FILES`, `AMD_DISPLAY_FILES`, and `AMD_GPU_RAS_FILES`.

## Control Flow
The file first establishes AMD path variables and compiler flags. It then appends core KMS objects, ASIC-family objects, per-block IP implementations, reset/MCA/AMDKFD/user queue objects, and optional subsystems. Later sections include AMDKFD, ACP, PM, display, ISP, and RAS Makefiles when corresponding kernel configs are active. The final rule exposes `amdgpu.o` through `obj-$(CONFIG_DRM_AMDGPU)`.

## Dependencies
The build depends on Kconfig symbols such as `CONFIG_DRM_AMDGPU`, `CONFIG_HSA_AMD`, `CONFIG_DRM_AMD_ACP`, `CONFIG_DRM_AMD_DC`, `CONFIG_DRM_AMD_ISP`, `CONFIG_ACPI`, `CONFIG_COMPAT`, and ASIC-family flags. It also relies on sibling Makefiles in `../amdkfd`, `../acp`, `../pm`, `../display`, and `../ras`.

## Integration Points
This file is the integration point that makes several listed sources reachable: `amdgpu_afmt.o`, `aldebaran_reg_init.o`, `aldebaran.o`, `amdgpu_aca.o`, `amdgpu_amdkfd.o`, `amdgpu_acp.o` under `CONFIG_DRM_AMD_ACP`, and `amdgpu_acpi.o` under `CONFIG_ACPI`. The object ordering reflects subsystem registration and availability to the final DRM driver.

## Risks
- Missing an object here can silently make a source file unused even if headers compile.
- Optional subsystem includes can introduce object-name conflicts or missing variables if their Makefiles change.
- Feature guards are build-contracts; moving code across guards without matching Kconfig changes can break minimal configurations.
- The include path list is broad, so accidental dependency creep is easy.

## Test/Build Signals
Build signals are kernel compile success for `CONFIG_DRM_AMDGPU=m/y` across representative configs: base DRM AMDGPU, `CONFIG_ACPI`, `CONFIG_HSA_AMD`, `CONFIG_DRM_AMD_ACP`, and `CONFIG_DRM_AMD_DC`. Warning policy is influenced by `CONFIG_DRM_AMDGPU_WERROR`, so W=1 or WERROR builds are useful for detecting new compile warnings.
