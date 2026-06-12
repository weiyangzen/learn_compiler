# Research: sources/linux/arch/x86/include/asm/dmi.h

## Purpose
Provides x86-specific constants and macros for DMI table access and mapping. The header is mostly declarative and is intended to be consumed by surrounding low-level code at compile time.

## Important APIs/Data Structures
Notable macros/constants: `_ASM_X86_DMI_H`, `dmi_early_remap`, `dmi_early_unmap`, `dmi_remap`, `dmi_unmap`.

## Control Flow
Most control flow is inlined into callers. The header encodes small fast paths directly in C or inline assembly, so runtime behavior depends on which helper each caller selects and which build-time configuration blocks are active.

## Dependencies
Direct dependencies are `linux/compiler.h`, `linux/init.h`, `linux/io.h`, `asm/setup.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to DMI table access and mapping.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are compile-time coupling to 4 include(s), 5 macro/constant definition(s), header size of about 23 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
