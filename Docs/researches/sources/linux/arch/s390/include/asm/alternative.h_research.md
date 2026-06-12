# Research: sources/linux/arch/s390/include/asm/alternative.h

## Purpose
Defines the runtime instruction-alternative infrastructure used to patch s390 code sequences based on facilities, features, or execution phase. It lets the architecture ship one binary that self-specializes after boot.

## Important APIs/Data Structures
- `struct alt_instr`: named data layout or tagged type defined here and consumed by other s390 code.
- `__apply_alternatives()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_ALTERNATIVE_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ALT_CTX_EARLY`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ALT_CTX_LATE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ALT_CTX_ALL`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ALT_TYPE_FACILITY`: macro/constant that encodes policy, ABI, or instruction metadata from this file.
- `ALT_TYPE_FEATURE`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/types.h>`, `<linux/stddef.h>`, `<linux/stringify.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__apply_alternatives`, `struct alt_instr`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_ALTERNATIVE_H`, `ALT_CTX_EARLY`, `ALT_CTX_LATE`, `ALT_CTX_ALL`. Structure layout is part of the validation story because consumers compile against these exact field definitions. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
