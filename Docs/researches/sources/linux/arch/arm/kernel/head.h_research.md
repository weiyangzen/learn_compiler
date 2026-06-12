# Research: sources/linux/arch/arm/kernel/head.h

## Purpose
Declares the minimal linker symbols and prototype needed by the early XIP data inflater.

## Important APIs/Data Structures
Exports `__data_loc`, `_edata_loc`, `_sdata`, and the prototype for `__inflate_kernel_data()`.

## Control Flow
The header contains no executable logic. It simply defines the early-boot data contract used by `head-inflate-data.c`.

## Dependencies
Relies on linker-provided symbol definitions and the `__init` annotation visible to including translation units.

## Integration Points
Included by `head-inflate-data.c` so the decompressor can locate compressed input bounds and its output destination without touching wider kernel state.

## Risks
The contract is tiny but strict: if the linker symbols do not describe the expected layout, early decompression writes to the wrong region.

## Test/Build Signals
Build success depends on the corresponding linker script exporting the declared symbols. Runtime correctness is inferred from successful XIP decompression.
