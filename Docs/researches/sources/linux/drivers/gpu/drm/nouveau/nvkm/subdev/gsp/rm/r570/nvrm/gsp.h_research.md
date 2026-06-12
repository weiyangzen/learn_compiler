# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/gsp.h

## Purpose
Provides the broad R570 GSP firmware ABI for static configuration, framebuffer region info, ACPI/platform data, system info, WPR metadata, RM boot parameters, FMC boot, SPDM, and heap sizing.

## Important APIs/Data Structures
Major structures include `NV2080_CTRL_CMD_FB_GET_FB_REGION_INFO_PARAMS`, `GspStaticConfigInfo`, `DOD_METHOD_DATA`, `JT_METHOD_DATA`, `MUX_METHOD_DATA`, `CAPS_METHOD_DATA`, `ACPI_METHOD_DATA`, `GSP_VF_INFO`, `GspSystemInfo`, `GspFwWprMeta`, `GSP_ARGUMENTS_CACHED`, `GSP_FMC_INIT_PARAMS`, `GSP_ACR_BOOT_GSP_RM_PARAMS`, `GSP_RM_PARAMS`, `GSP_SPDM_PARAMS`, and `GSP_FMC_BOOT_PARAMS`. It also defines heap-size macros for LibOS and GPU generations.

## Control Flow
The header is declarative. Boot code fills RM parameters and WPR metadata before firmware start, then RPC setup code exchanges static and system information after RM becomes reachable.

## Dependencies
Depends on `nvrm/nvtypes.h` and includes `engine.h`. Consumers must also understand Nouveau memory, ACPI, PCI, and GSP shared-memory setup.

## Integration Points
Central to R570 `gsp.c`, R570 `rm.c`, TU102/TU116 GSP loading, and shared R535 helper code that reads framebuffer and ACPI fields.

## Risks
This file is the most ABI-sensitive part of the group. Padding, scalar width, heap-size constants, WPR offsets, or ACPI validity fields that diverge from firmware expectations can prevent boot or corrupt resume state.

## Test/Build Signals
Successful GSP firmware boot, RM RPC queue initialization, static-info retrieval, framebuffer region import, and suspend/resume are the practical validation signals. Compile failures usually indicate generated ABI drift or missing type definitions.
