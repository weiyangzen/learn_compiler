# Research: sources/linux/drivers/staging/media/atomisp/pci/cell_params.h

## Purpose
Defines SP cell/cache and FIFO parameter constants for AtomISP firmware/system configuration.

## Important APIs/Data Structures
Macros describe SP PMEM log width, icache tag/set/way/address bits, computed `SP_ICACHE_ADDRESS_BITS`, `SP_PMEM_DEPTH`, FIFO depths, and slave bus burst size.

## Control Flow
No runtime flow. Values are compile-time configuration constants used by low-level system or firmware interface code.

## Dependencies
Uses `BIT()` for `SP_PMEM_DEPTH`; consumers must include an environment where `BIT` is available.

## Integration Points
Integrates with hardware resource sizing and generated/system-level CSS code that needs SP memory/cache geometry.

## Risks
Incorrect constants can desynchronize host assumptions from firmware/hardware memory layout. FIFO depths are all zero, so consumers must not infer usable FIFOs without checking platform context.

## Test/Build Signals
Compilation validates macro availability. Hardware bring-up and firmware load/run behavior are the meaningful runtime signals.
