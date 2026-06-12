# Research: sources/linux/arch/m68k/include/asm/mcfqspi.h

## Purpose
Declares QSPI register definitions.

## Important APIs/Data Structures
- Types: `struct mcfqspi_cs_control`, `struct mcfqspi_platform_data`
- Call surface: `int`, `void`
- Constants/macros: `mcfqspi_h`

## Control Flow
It then exposes compile-time constants and inline selection logic rather than runtime control flow. Any executable behavior is limited to small inline helpers such as `int`, `void`.

## Dependencies
- Dependencies are mostly implicit via the build system and compile-time configuration symbols visible in the surrounding arch tree.

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
Hardware register headers are vulnerable to incorrect bit assignments or address definitions, which compile cleanly but misdrive devices at runtime.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
