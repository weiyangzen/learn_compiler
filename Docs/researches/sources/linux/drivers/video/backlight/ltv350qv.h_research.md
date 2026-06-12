# Research: sources/linux/drivers/video/backlight/ltv350qv.h

## Purpose
`ltv350qv.h` defines Samsung LTV350QV register addresses and bitfield helpers used by `ltv350qv.c`. It documents the panel controller command vocabulary for interface, timing, gamma, and power configuration.

## Important APIs/Data Structures
The header provides opcode constants `LTV_OPC_INDEX` and `LTV_OPC_DATA`, register addresses such as `LTV_IFCTL`, `LTV_DATACTL`, `LTV_ENTRY_MODE`, `LTV_GATECTL1/2`, `LTV_PWRCTL1/2`, and bit macros for scan direction, polarity, data format, timing, VCOM, and current settings.

## Control Flow
The header has no runtime control flow. It is included by the LTV350QV driver, which combines these macros into SPI register writes during power-on and power-off.

## Dependencies
It has only C preprocessor dependencies and is intended for use with SPI LCD driver code.

## Integration Points
`ltv350qv.c` consumes the constants directly to build panel register values. Any additional driver for the same controller could reuse the definitions.

## Risks
Bitfield macros do not validate input beyond masking in selected helpers. Incorrect macro combinations can generate valid-looking but wrong panel settings.

## Test/Build Signals
Build validation is compiler use by `ltv350qv.c`. Runtime validation is indirect through successful panel initialization and stable display timing.
