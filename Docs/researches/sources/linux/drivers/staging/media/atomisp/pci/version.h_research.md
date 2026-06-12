# Research: sources/linux/drivers/staging/media/atomisp/pci/version.h

## Purpose
This header defines the HRT interface version used by AtomISP/Hive runtime support.

## Important APIs/Data Structures
It provides `HRT_VERSION_MAJOR`, `HRT_VERSION_MINOR`, and combined `HRT_VERSION` macros, currently representing version 1.4.

## Control Flow
There is no executable flow. Consumers use these macros for compile-time checks, diagnostics, or conditional support.

## Dependencies
The header has no includes and is guarded by `HRT_VERSION_H`.

## Integration Points
It is a low-level version contract for code that depends on the HRT runtime interface used by AtomISP CSS support.

## Risks
The combined version macro is token-like (`1_4`) rather than a numeric expression, so consumers must treat it consistently. Version changes require coordinated updates with any HRT-dependent code.

## Test and Build Signals
Build signals are successful macro expansion in HRT users. Runtime impact is indirect through correct feature/version selection where these macros are consulted.
