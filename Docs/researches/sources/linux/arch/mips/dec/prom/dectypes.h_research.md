# Research: sources/linux/arch/mips/dec/prom/dectypes.h

## Purpose
- Defines numeric DEC system-type codes used to decode PROM machine identifiers.

## Important APIs and Data Structures
- Enumerates constants such as `DS2100_3100`, `DS5000_200`, `DS5000_1XX`, `DS5000_2X0`, `DS5800`, `DS5400`, `DS5000_XX`, `DS5500`, and `DS5100`.

## Control Flow
- No executable control flow; the constants are consumed by switch statements in machine-identification code.

## Dependencies
- Pure preprocessor header with no external requirements.

## Integration Points
- Included by `prom/identify.c` to map PROM system IDs into Linux `mips_machtype` values.

## Risks
- Any mismatch with actual PROM encoding would misidentify the platform and cascade into wrong setup paths.

## Test/Build Signals
- Indirect signal is correct machine detection and board-specific initialization selection.
