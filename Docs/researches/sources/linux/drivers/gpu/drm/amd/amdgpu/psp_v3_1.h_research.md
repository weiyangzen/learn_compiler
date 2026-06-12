# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v3_1.h

## Purpose
`psp_v3_1.h` declares the PSP v3.1 callback installer and several alignment/table constants used by older PSP bootloader flows.

## Important APIs/Data Structures
The header defines anonymous enum constants `PSP_DIRECTORY_TABLE_ENTRIES`, `PSP_BINARY_ALIGNMENT`, `PSP_BOOTLOADER_1_MEG_ALIGNMENT`, and `PSP_BOOTLOADER_8_MEM_ALIGNMENT`. It declares `psp_v3_1_set_psp_funcs`.

## Control Flow
There is no executable logic.

## Dependencies
It includes `amdgpu_psp.h` for `struct psp_context`.

## Integration Points
Common PSP setup uses the setter. The constants document bootloader alignment expectations for binaries and directory tables in the v3.1 generation.

## Risks
Changing alignment constants can break firmware layout assumptions. Since the enums are anonymous constants, they are compile-time only and have no runtime validation here.

## Test/Build Signals
Compile/link success for the setter and any users of the constants are the main signals; firmware boot failures would indicate mismatched alignment behavior.
