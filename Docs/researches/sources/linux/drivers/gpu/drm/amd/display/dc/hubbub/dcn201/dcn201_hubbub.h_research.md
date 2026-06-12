# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn201/dcn201_hubbub.h

## Purpose
Declares the DCN2.01 hubbub register/mask lists and constructor.

## Important APIs and Data Structures
- `HUBBUB_REG_LIST_DCN201()` includes common hubbub registers, VM watermark registers, and `DCHUBBUB_CRC_CTRL`.
- `HUBBUB_MASK_SH_LIST_DCN201()` includes common masks and global timer refdiv.
- `hubbub201_construct()` initializes a `struct dcn20_hubbub` for DCN2.01.

## Control Flow
No executable logic is present. This header provides register metadata macros and the constructor declaration.

## Dependencies
It includes `dcn20/dcn20_hubbub.h` and inherits the shared DCN2 hubbub object layout.

## Integration Points
DCN2.01 resource files use these macros and constructor to bind DCN2.01 register tables to the hubbub backend.

## Risks
The register list is much smaller than DCN2.0, so reused helper functions must only touch registers present in this variant. Missing VM/aperture registers align with null VM init callbacks in the C file.

## Test and Build Signals
Compile-time macro expansion and constructor resolution validate integration. Runtime validation includes DCN2.01 mode set and watermark programming without invalid register access.
