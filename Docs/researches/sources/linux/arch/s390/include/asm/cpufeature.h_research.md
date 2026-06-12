# Research: sources/linux/arch/s390/include/asm/cpufeature.h

## Purpose
Exports easy-to-read predicates for testing s390 facility bits. It turns raw feature numbering into stable boolean helpers used throughout the architecture code.

## Important APIs/Data Structures
- `cpu_have_feature()`: visible helper or internal step that shapes how callers use this file.
- `__ASM_S390_CPUFEATURE_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `cpu_feature`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `cpu_has_bear`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `cpu_has_edat1`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `cpu_has_edat2`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `cpu_has_gs`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<asm/facility.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `cpu_have_feature`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ASM_S390_CPUFEATURE_H`, `cpu_feature`, `cpu_has_bear`, `cpu_has_edat1`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
