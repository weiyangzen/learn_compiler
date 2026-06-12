# Research: sources/linux/arch/mips/ath79/common.h

## Purpose
This header collects shared ath79 constants and declarations for low-level common helpers.

## Important APIs/Data Structures
- Memory probing bounds: `ATH79_MEM_SIZE_MIN` and `ATH79_MEM_SIZE_MAX`.
- Declaration of `ath79_ddr_ctrl_init()`.

## Control Flow
No runtime logic.

## Dependencies
- Linux integer types.
- Implementation in `common.c`.

## Integration Points
Included by `setup.c` and other ath79 sources that need the common DDR-control helper or shared memory bounds.

## Risks
- The memory bounds constrain `detect_memory_region()` in `setup.c`; if future hardware exceeds them, this header would need revision.

## Test/Build Signals
- Build-time inclusion and correct memory detection behavior are the main signals.
