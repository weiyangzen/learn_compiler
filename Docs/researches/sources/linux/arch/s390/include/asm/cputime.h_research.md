# Research: sources/linux/arch/s390/include/asm/cputime.h

## Purpose
Defines small cputime helpers for s390, especially conversions and idle-time accounting hooks. It is thin, but it binds generic scheduler/accounting code to the architecture timebase.

## Important APIs/Data Structures
- `account_idle_time_irq()`: visible helper or internal step that shapes how callers use this file.
- `_S390_CPUTIME_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `cputime_to_nsecs`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/types.h>`, `<asm/timex.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `account_idle_time_irq`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_S390_CPUTIME_H`, `cputime_to_nsecs`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
