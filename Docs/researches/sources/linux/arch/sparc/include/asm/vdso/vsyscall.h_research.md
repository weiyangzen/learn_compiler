# Research: sources/linux/arch/sparc/include/asm/vdso/vsyscall.h

## Purpose
SPARC VDSO/vsyscall integration constants layered on top of the generic vsyscall helpers.

## Important APIs/Data Structures
- Key macros/constants: `__VDSO_PAGES`.

## Control Flow
Control flow is almost entirely inherited from the generic header being included. This file exists so SPARC can opt into that flow while still reserving space for local constants or overrides.

## Dependencies
- Direct includes: `<asm-generic/vdso/vsyscall.h>`.
- Generic-header reuse is part of the contract, so behavior is inherited rather than fully local.

## Integration Points
It integrates the architecture VDSO payload declarations with the generic VDSO install and mapping logic.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC VDSO header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Because it leans on `asm-generic` infrastructure, generic subsystem compile coverage is part of its effective test surface.
