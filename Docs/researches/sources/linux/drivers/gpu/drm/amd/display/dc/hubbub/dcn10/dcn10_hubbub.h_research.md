# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn10/dcn10_hubbub.h

## Purpose
Defines the base DCN hubbub register metadata, field lists, object layout, and DCN1.0 public hubbub APIs. Later DCN hubbub headers build on many of these macros and structures.

## Important APIs and Data Structures
- `struct dcn_hubbub_registers` holds a broad set of hubbub register addresses.
- `struct dcn_hubbub_shift` and `struct dcn_hubbub_mask` aggregate field metadata for common, stutter, HVM, retention, DCN3.x, and DCN4.x fields.
- `struct dcn10_hubbub` embeds `struct hubbub`, register metadata, debug index, and watermark cache.
- Register list macros describe common, VM, self-refresh, and DCN10-specific aperture registers.
- Function prototypes expose watermark programming, self-refresh control, pstate verification, DCHUB update, soft reset, global timer, and aperture readback.

## Control Flow
The header supplies macro-expanded register and field lists rather than executable logic. Runtime dispatch is through `struct hubbub_funcs` installed by implementation files.

## Dependencies
It includes `core_types.h` and `dchubbub.h`, and relies on AMD display register macros such as `SR` and field macro conventions.

## Integration Points
This header is shared by DCN1.x through later hubbub generations. Resource files use its register/field macros, and implementation files use its object layout and prototypes to share common functionality.

## Risks
The register/field structures have grown to include fields for many generations, which increases the chance of missing or zero masks on a particular ASIC. The mask struct has one DCN4.2 field declared as `uint8_t` while most masks are `uint32_t`, which should be checked against usage.

## Test and Build Signals
Compile-time generation of per-ASIC register tables validates macro names. Runtime signals include all hubbub versions using this shared metadata without null or wrong field masks.
