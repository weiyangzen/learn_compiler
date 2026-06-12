# Research: sources/linux/drivers/staging/media/atomisp/pci/isp2400_support.h

## Purpose
Provides ISP2400 host-side helper macros for memory/vector type compatibility and memory master-port address access.

## Important APIs/Data Structures
Defines fallback vector typedefs when `ISP2400_VECTOR_TYPES` is not set. Macros wrap VAMEM store operations, DMEM/VMEM property access, master-port address derivation, and optional histogram memory access under `ISP_HAS_HIST`.

## Control Flow
No executable flow. Macros expand into HRT memory/property operations.

## Dependencies
Depends on HRT memory/property macros such as `HRT_PROC_TYPE_PROP`, `hrt_mem_store_16`, and `hrt_mem_master_port_address`.

## Integration Points
Used by host code that includes Hive/ISP headers and needs to address ISP memories.

## Risks
Macro arguments may be evaluated inside nested HRT macros. Incorrect cell identifiers or memory properties result in invalid hardware memory access.

## Test/Build Signals
Compile validates HRT macro availability. Hardware/simulation tests should exercise DMEM, VMEM, VAMEM, and histogram address helpers.
