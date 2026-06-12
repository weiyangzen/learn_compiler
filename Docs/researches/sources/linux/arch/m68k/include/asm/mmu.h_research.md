# Research: sources/linux/arch/m68k/include/asm/mmu.h

## Purpose
Selects the architecture-level `mm_context_t` representation for m68k, using a plain unsigned long for MMU kernels and the generic fallback type for NOMMU builds.

## Important APIs/Data Structures
- Types: `mm_context_t`
- Constants/macros: `__MMU_H`

## Control Flow
The header first pulls in `asm-generic/mmu.h` to inherit base types/configuration gates. It then exposes compile-time constants and inline selection logic rather than runtime control flow.

## Dependencies
- Direct includes: `asm-generic/mmu.h`

## Integration Points
This header is consumed by arch/m68k C or assembly code and by generic kernel subsystems that need an m68k-specific specialization.

## Risks
The main risk is ABI or layout drift: callers assume these constants and types exactly match low-level CPU, assembly, or userspace expectations.

## Test/Build Signals
Build signals are downstream compile success for the configurations that include this header. Runtime confidence depends on the subsystem that consumes the exported constants or inline helpers.
