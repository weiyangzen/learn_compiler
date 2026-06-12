# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_atomfirmware.h

## Purpose
This header exposes the atomfirmware helper API for newer AMDGPU BIOS table formats. It also provides a macro for converting atomfirmware master-table member names into table indexes.

## Important APIs/Data Structures
- `get_index_into_master_table(master_table, table_name)` computes an index by dividing a field offset by `sizeof(uint16_t)`, matching atomfirmware master table layout.
- Declarations expose firmware capability, GPU virtualization support, scratch setup, framebuffer scratch allocation, integrated/UMC/VRAM memory information, UMA carveout information, clock/GFX info, ECC/RAS/memory-training/dynamic-boot queries, firmware-reserved FB size, and ASIC init execution.
- The header references `struct amdgpu_uma_carveout_info` and `struct amdgpu_device` through AMDGPU includes supplied by includers.

## Control Flow
- The header has no runtime logic beyond the table-index macro. Runtime behavior is implemented by `amdgpu_atomfirmware.c`.

## Dependencies
- Depends on atomfirmware master table definitions being visible where the macro is used.
- Depends on AMDGPU core type declarations for function prototypes.

## Integration Points
- `amdgpu_atombios.c` calls scratch/fb-scratch/capability helpers during ATOM context initialization for atomfirmware devices.
- AMDGPU initialization, memory, RAS, clock, and GFX code can call the declared helpers to query BIOS-derived platform data.

## Risks
- The index macro relies on exact struct layout and 16-bit table entries; it must only be used with compatible atomfirmware master-table structs.
- Prototypes returning booleans versus negative errno integers carry different failure semantics; callers need to preserve those distinctions.

## Test/Build Signals
- Build coverage comes from atomfirmware-capable AMDGPU configurations.
- Compile failures around this header usually indicate missing AMDGPU type declarations or changed atomfirmware master table layouts.
