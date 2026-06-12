# Research: sources/linux/arch/s390/include/asm/arch-stackprotector.h

## Purpose
Provides the s390-specific entry points that apply stack protector state during early and regular initialization. It exists so generic stack-protector code can call into architecture code at the right times.

## Important APIs/Data Structures
- `__stack_protector_apply_early()`: visible helper or internal step that shapes how callers use this file.
- `__stack_protector_apply()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_ARCH_STACKPROTECTOR_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- No direct includes; the file is largely self-contained and intended to be included from already-prepared compilation units.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `__stack_protector_apply_early`, `__stack_protector_apply`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Translation and control-register helpers are tightly coupled to low-level entry/MM code, making misuse catastrophic rather than recoverable.
- Bitfield mistakes can be silent until a rare address-space or fault path executes.
- Some helpers manipulate interrupt or preemption state, so call-site context rules matter.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_ARCH_STACKPROTECTOR_H`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
