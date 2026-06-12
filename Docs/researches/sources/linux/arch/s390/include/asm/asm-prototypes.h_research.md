# Research: sources/linux/arch/s390/include/asm/asm-prototypes.h

## Purpose
Centralizes assembly-visible prototypes and architecture-specific low-level declarations. It ensures assembly stubs and special runtime helpers are declared consistently when mixed with generic asm prototypes.

## Important APIs/Data Structures
- `__ashlti3()`: visible helper or internal step that shapes how callers use this file.
- `__ashrti3()`: visible helper or internal step that shapes how callers use this file.
- `__lshrti3()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/kvm_host.h>`, `<linux/ftrace.h>`, `<asm/bug.h>`, `<asm/fpu.h>`, `<asm/nospec-branch.h>`, `<asm-generic/asm-prototypes.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__ashlti3`, `__ashrti3`, `__lshrti3`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
