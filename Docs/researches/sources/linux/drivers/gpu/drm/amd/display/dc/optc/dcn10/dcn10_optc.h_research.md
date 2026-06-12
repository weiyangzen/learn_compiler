# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn10/dcn10_optc.h

## Purpose
This header defines the base DCN timing-generator/OPTC register contract, field lists, register metadata structures, and DCN10 initialization entry point used by AMD Display Core.

## Important APIs/Data Structures
- `DCN10TG_FROM_TG()` casts `struct timing_generator` to `struct optc`.
- `TG_COMMON_REG_LIST_DCN()` and `TG_COMMON_REG_LIST_DCN1_0()` enumerate OTG, ODM, VTG, GSL, CRC, test-pattern, and manual-flow registers.
- `OPTC_REG_VARIABLE_LIST_DCN` defines a broad register storage structure shared by DCN generations, with fields for timing, locks, interrupts, CRC, DSC, ODM, DRR, underflow, snapshots, and newer OTG controls.
- `OPTC_REG_VARIABLE_LIST_DCN42` adds newer CRC/PWA fields to the shared `struct dcn_optc_registers`.
- `TG_COMMON_MASK_SH_LIST_DCN()` and `TG_COMMON_MASK_SH_LIST_DCN1_0()` enumerate field masks and shifts for timing, blanking, locks, stereo, vtotal, triggers, status, clock, interrupts, CRC, and test patterns.
- `TG_REG_FIELD_LIST*` macros define shift/mask struct members for base and later DCN generations.
- `struct dcn_optc_registers`, `struct dcn_optc_shift`, and `struct dcn_optc_mask` hold generated metadata.
- `dcn10_timing_generator_init()` installs the DCN10 vtable and limits.

## Control Flow
This header feeds generated register metadata into `dcn10_optc.c` and later generation implementations. Runtime control flows through a `struct timing_generator` vtable installed by `dcn10_timing_generator_init()`, with register access resolved through the metadata declared here.

## Dependencies
It includes `optc.h` and relies on common DC timing-generator types, generated register macros (`SRI`, `SR`, `SF`), field names from ASIC register headers, and kernel `container_of`.

## Integration Points
All listed later OPTC headers include or build on this header. Resource factories allocate `struct optc`, attach register/shift/mask tables generated from these macros, then initialize the vtable through generation-specific init functions.

## Risks
The header is a high-density register contract. Field duplication, optional generation fields, or mismatches with generated register headers can cause either build failures or subtle hardware programming bugs. Because later generations append fields into the same shift/mask structures, ordering and macro compatibility are critical.

## Test/Build Signals
Compilation across DCN10 through DCN42 is the main structural test. Runtime signals include successful modesets, register readbacks, CRC, DRR, blanking, stereo, and interrupt setup using the fields defined here.
