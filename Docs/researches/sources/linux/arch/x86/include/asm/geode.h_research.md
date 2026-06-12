# Research: sources/linux/arch/x86/include/asm/geode.h

## Purpose
Provides CPU-identification helpers for AMD Geode GX and LX processors.

## Important APIs/Data Structures
- Important macros/constants: `_ASM_X86_GEODE_H`

## Control Flow
Callers inspect `boot_cpu_data` through the inline predicates `is_geode_gx()`, `is_geode_lx()`, and `is_geode()`.

## Dependencies
- Direct includes: `<asm/processor.h>`, `<linux/io.h>`, `<linux/cs5535.h>`.
- Build signal from the file itself: approximately 33 lines of declarations/macros, which indicates this header is mostly declarative.

## Integration Points
Used by platform-specific code that needs to gate workarounds or feature use on Geode CPU family/model detection.

## Risks
The helpers are small, but they hardcode vendor/family/model tuples; stale detection would misapply platform quirks.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
