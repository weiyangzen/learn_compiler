# Research: sources/linux/arch/arm64/include/asm/clocksource.h

## Purpose
Acts as a thin bridge from arm64 architecture code to the VDSO clocksource definitions.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_CLOCKSOURCE_H`.

## Control Flow
There is no local control flow; inclusion is the product.

## Dependencies
- Direct header dependencies: `<asm/vdso/clocksource.h>`.

## Integration Points
Keeps architecture consumers and the VDSO clocksource interface aligned without duplicating definitions.

## Risks
Because it is only a wrapper, drift usually shows up as include breakage or mismatched declarations rather than local runtime faults.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
