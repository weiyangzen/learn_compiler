# Research: sources/linux/arch/s390/include/asm/dis.h

## Purpose
Declares disassembly helpers for printing s390 instructions around a code address or function. It is a support header for debugging and diagnostics paths.

## Important APIs/Data Structures
- `struct pt_regs`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct s390_insn`: named data layout or tagged type defined here and consumed by other s390 code.
- `show_code()`: visible helper or internal step that shapes how callers use this file.
- `print_fn_code()`: visible helper or internal step that shapes how callers use this file.
- `__ASM_S390_DIS_H__`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<asm/dis-defs.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `show_code`, `print_fn_code`, `struct pt_regs`, `struct s390_insn`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Small headers like this are easy to treat as trivial, but they still encode architecture assumptions that propagate widely.
- If a macro expands differently than callers expect, failures can appear far from the definition site.
- Coverage is usually indirect through the subsystems that include the header.

## Test/Build Signals
Compile-time signal is the macro surface, especially `__ASM_S390_DIS_H__`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
