# Research: sources/linux/include/linux/mfd/syscon/atmel-matrix.h

## Purpose
This header defines Atmel system matrix syscon register offsets and bit fields for bus matrix, chip-select, DDR, USB pull-up, and remap control.

## Important APIs and Data Structures
The dominant symbol family is `AT91_MATRIX` across 112 lines. Representative macros/constants: `AT91SAM9260_MATRIX_MCFG`, `AT91SAM9260_MATRIX_SCFG`, `AT91SAM9260_MATRIX_PRS`, `AT91SAM9260_MATRIX_MRCR`, `AT91SAM9260_MATRIX_EBICSA`, `AT91SAM9261_MATRIX_MRCR`, `AT91SAM9261_MATRIX_SCFG`, `AT91SAM9261_MATRIX_TCR`, `AT91SAM9261_MATRIX_EBICSA`, `AT91SAM9261_MATRIX_USBPUCR`, `AT91SAM9263_MATRIX_MCFG`, `AT91SAM9263_MATRIX_SCFG`, `AT91SAM9263_MATRIX_PRS`, `AT91SAM9263_MATRIX_MRCR`, `AT91SAM9263_MATRIX_TCR`, `AT91SAM9263_MATRIX_EBI0CSA`, and 70 more. Enums and enum-style groups: none declared in this header.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. The constants are meant for syscon/regmap users that already obtained a system-controller regmap.

## Integration Points
Integration points include device-tree compatible and phandle lookups, platform drivers that request syscon regmaps, and subsystem code that updates shared SoC control registers.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Syscon registers are often shared across subsystems, so read-modify-write users must preserve unrelated bits and coordinate ownership.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; device-tree compatible/phandle lookups resolve to the intended regmap.
