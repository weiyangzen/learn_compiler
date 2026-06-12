# Research: sources/linux/arch/mips/ralink/common.h

## Purpose
This header defines the shared Ralink SoC information structure and declares common platform helper APIs used across the Ralink MIPS sources.

## Important APIs/data structures
- `RAMIPS_SYS_TYPE_LEN`: fixed-size buffer length for `sys_type`.
- `struct ralink_soc_info`: stores system type text, DT compatible string, memory geometry, and an optional memory-detection callback.
- Declarations for `soc_info`, `ralink_of_remap()`, and `prom_soc_init()`.

## Control flow
The header contains no executable flow. It exists to let the SoC-identification, memory-detection, and common boot code share one data structure and API contract.

## Dependencies
- Included by multiple Ralink platform sources.
- Assumes a single global `soc_info` instance is defined elsewhere.

## Integration points
- `prom_soc_init()` implementations in SoC-specific files populate `struct ralink_soc_info`.
- Time, memory, and platform-identification code use the shared fields and helper declarations defined here.

## Risks
- The shared structure is mutable global state; ordering issues can arise if consumers read fields before SoC init populates them.

## Test/build signals
- Build success confirms the common interface remains consistent across the Ralink platform sources.
