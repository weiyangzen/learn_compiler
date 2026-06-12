# Research: sources/linux/arch/x86/include/asm/elfcore-compat.h

## Purpose
Provides x86-specific constants and macros for ELF ABI and execution metadata. The header is mostly declarative and is intended to be consumed by surrounding low-level code at compile time.

## Important APIs/Data Structures
Important types or enums: `user_regs_struct`, `i386_elf_prstatus`, `compat_elf_prstatus_common`, `user_regs_struct32`, `compat_elf_prstatus`. Notable macros/constants: `_ASM_X86_ELFCORE_COMPAT_H`, `PRSTATUS_SIZE`, `SET_PR_FPVALID`.

## Control Flow
There is little or no runtime flow in the header itself. It is consumed by other code which interprets the macro definitions and constants during compilation or low-level initialization.

## Dependencies
Direct dependencies are `asm/user32.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to ELF ABI and execution metadata.

## Risks
The interface sits close to hardware or ABI boundaries, so incorrect constants, layouts, or call sequencing would cause failures that are severe and architecture-specific.

## Test/Build Signals
Relevant signals are compile-time coupling to 1 include(s), 3 macro/constant definition(s), header size of about 32 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
