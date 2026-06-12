# Research: sources/linux/arch/mips/vdso/genvdso.h

## Purpose
Provides the ELF-class-specific helpers used by genvdso to patch ABI-flags sections and harvest required symbol offsets from vDSO binaries.

## Important APIs/Data Structures
- inline/helper `FUNC()`

## Control Flow
- Control flow is mostly inlined into callers through: `FUNC()` -> `ELF, swap_uint16`; `FUNC()` -> `ELF, swap_uint16`.

## Dependencies
- Dependencies are mostly implicit in the source form and build placement of this file.

## Integration Points
- Included by other translation units, so any macro, inline helper, or structure layout change propagates into every consumer at compile time.

## Risks
- Header changes can create broad ABI or code-generation fallout because consumers inline the resulting definitions rather than calling through a stable boundary.
- vDSO code must preserve userspace ABI, ELF shape, and relocation-free constraints simultaneously, so even minor cleanups can break old toolchains or loaders.

## Test/Build Signals
- The header contributes no standalone tests; build success and downstream runtime behavior are the practical validation signals.
