# Research: sources/linux/arch/s390/include/asm/fprobe.h

## Purpose
Adds the s390-specific fprobe pattern definitions on top of the generic fprobe interface. It is a tiny architecture shim that keeps probing code aware of s390 instruction headers.

## Important APIs/Data Structures
- `_ASM_S390_FPROBE_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `FPROBE_HEADER_MSB_PATTERN`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<asm-generic/fprobe.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is purely through inclusion: other compilation units include this header to pick up architecture constants or build annotations.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_FPROBE_H`, `FPROBE_HEADER_MSB_PATTERN`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
