# Research: sources/linux/arch/powerpc/include/asm/dcr-regs.h

## Purpose
Collects common fixed and indirect DCR/SDR/CPR register numbers and bitfields used across IBM/AMCC 4xx processors.

## Important APIs/data structures
The file defines base configuration registers such as `DCRN_CPR0_CONFIG_ADDR`, `DCRN_SDR0_CONFIG_ADDR`, fixed SDR registers like `SDR0_PFC*` and `SDR0_MFR`, SRAM controller offsets, L2 cache controller offsets and bitfields, I2O/DMA control registers, and MQ queue register offsets.

## Control flow
There is no executable flow. Driver and platform code use these symbolic offsets with the DCR accessors from `dcr-native.h` or `dcr.h` to read and write device control state.

## Dependencies
The header is self-contained as a register namespace, though it is intended to be paired with DCR accessor headers.

## Integration points
Used by 4xx platform setup and drivers needing core DCR/SDR/CPR definitions outside device-tree described per-device register sets.

## Risks
These are shared hardware register encodings. Using the wrong offset against the wrong base address or CPU variant can misconfigure core clocks, SRAM, cache, or DMA blocks.

## Test/build signals
Build signals include successful compilation of 4xx platform code. Runtime confidence comes from correct board initialization and stable operation of DCR-controlled subsystems.
