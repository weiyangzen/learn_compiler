# Research: sources/linux/arch/powerpc/platforms/pseries/rtas-fadump.h

## Purpose
This header defines the RTAS firmware-assisted dump wire formats and constants used by the pseries fadump implementation. It describes dump sections, the top-level registration structure, and the firmware register-save layout consumed by the capture-kernel parser.

## Important APIs/Data Structures
- Section identifiers such as `RTAS_FADUMP_CPU_STATE_DATA`, `RTAS_FADUMP_HPTE_REGION`, `RTAS_FADUMP_REAL_MODE_REGION`, and `RTAS_FADUMP_PARAM_AREA`.
- `struct rtas_fadump_section` and `struct rtas_fadump_section_header`: the on-wire `ibm,configure-kernel-dump` layout.
- `struct rtas_fadump_mem_struct`: header plus up to ten sections.
- `struct rtas_fadump_reg_save_area_header` and `struct rtas_fadump_reg_entry`: firmware CPU-register dump format.

## Control Flow
As a header, it does not drive execution directly, but it determines how `rtas-fadump.c` constructs registrations, interprets active dump metadata, and walks saved register streams. Macros such as `RTAS_FADUMP_SKIP_TO_NEXT_CPU()` encode common parser control flow.

## Dependencies
It depends only on endian integer types and helper macros already available in the including context. The semantics come from PAPR and RTAS dump firmware rather than other local source files.

## Integration Points
Its primary consumer is `rtas-fadump.c`. More broadly, it is part of the contract between Linux and PowerVM firmware for fadump registration and post-crash parsing.

## Risks
Any structure-layout change here would be ABI-breaking against firmware, so alignment, packing, field width, and section-count constants are critical. The maximum-section assumptions directly limit how many boot-memory regions can be represented.

## Test/Build Signals
The strongest signal is successful compilation of `rtas-fadump.c` and correct runtime parsing/registration on firmware-assisted dump systems. There are no standalone tests attached to the header itself.
