# Research: sources/linux/arch/s390/include/asm/archrandom.h

## Purpose
Implements the architecture random-number hooks on top of s390 CPACF true-random support. The header bridges generic kernel randomness APIs and hardware-backed entropy collection.

## Important APIs/Data Structures
- `DECLARE_STATIC_KEY_FALSE()`: visible helper or internal step that shapes how callers use this file.
- `in_task()`: visible helper or internal step that shapes how callers use this file.
- `cpacf_trng()`: visible helper or internal step that shapes how callers use this file.
- `atomic64_add()`: visible helper or internal step that shapes how callers use this file.
- `_ASM_S390_ARCHRANDOM_H`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
This file is primarily a header, so it contributes compile-time control flow rather than a standalone runtime path. Consumers include it, then call its inline helpers or rely on its macros/declarations to steer low-level code generation and runtime sequencing in the surrounding s390 subsystem.

## Dependencies
- Direct includes: `<linux/static_key.h>`, `<linux/preempt.h>`, `<linux/atomic.h>`, `<asm/cpacf.h>`.
- Most semantic dependencies are architecture-local: callers must pair this file with the rest of the s390 include stack so its types, asm helpers, and configuration assumptions are satisfied.

## Integration Points
Integration is through inclusion and direct symbol use. Typical anchors are `DECLARE_STATIC_KEY_FALSE`, `in_task`, `cpacf_trng`, `atomic64_add`, which other s390 subsystems include to avoid duplicating hardware layouts or asm wrappers.

## Risks
- Hardware capability probing and instruction wrappers must handle unavailable facilities safely.
- Incorrect buffer-size, alignment, or register conventions can corrupt cryptographic operations or misreport entropy support.
- The code path is performance sensitive, so fixes must balance correctness against inlining and instruction selection.

## Test/Build Signals
Compile-time signal is the macro surface, especially `_ASM_S390_ARCHRANDOM_H`. There are no direct self-tests in the header; verification is indirect through s390 build coverage and the runtime subsystems that include it.
