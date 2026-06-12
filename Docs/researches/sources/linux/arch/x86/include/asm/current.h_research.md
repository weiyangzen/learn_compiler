# Research: sources/linux/arch/x86/include/asm/current.h

## Purpose
Provides x86-specific constants and macros for x86 architecture support. The header is mostly declarative and is intended to be consumed by surrounding low-level code at compile time.

## Important APIs/Data Structures
Important types or enums: `task_struct`. Notable macros/constants: `_ASM_X86_CURRENT_H`, `current`.

## Control Flow
Most control flow is inlined into callers. The header encodes small fast paths directly in C or inline assembly, so runtime behavior depends on which helper each caller selects and which build-time configuration blocks are active.

## Dependencies
Direct dependencies are `linux/build_bug.h`, `linux/compiler.h`, `linux/cache.h`, `asm/percpu.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to x86 architecture support.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are compile-time coupling to 4 include(s), 2 macro/constant definition(s), header size of about 33 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
