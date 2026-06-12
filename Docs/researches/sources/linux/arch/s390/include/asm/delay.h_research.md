# Research: sources/linux/arch/s390/include/asm/delay.h

## Purpose
Provides the architecture delay primitives used for `ndelay`, `udelay`, and `mdelay`. These are busy-wait interfaces, so precision and calibration assumptions matter.

## Important APIs/Data Structures
- `__ndelay()`: visible helper or internal step that shapes how callers use this file.
- `__udelay()`: visible helper or internal step that shapes how callers use this file.
- `__delay()`: visible helper or internal step that shapes how callers use this file.
- `_S390_DELAY_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ndelay`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `udelay`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `mdelay`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__ndelay`, `__udelay`, `__delay`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_S390_DELAY_H`, `ndelay`, `udelay`, `mdelay`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
