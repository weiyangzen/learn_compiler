# Research: sources/linux/arch/x86/include/asm/entry-common.h

## Purpose
Provides x86-specific constants and macros for entry/exit path support. The header is mostly declarative and is intended to be consumed by surrounding low-level code at compile time.

## Important APIs/Data Structures
Important types or enums: `pt_regs`. Notable macros/constants: `_ASM_X86_ENTRY_COMMON_H`, `arch_enter_from_user_mode`, `arch_exit_to_user_mode_prepare`, `arch_exit_to_user_mode`.

## Control Flow
Most control flow is inlined into callers. The header encodes small fast paths directly in C or inline assembly, so runtime behavior depends on which helper each caller selects and which build-time configuration blocks are active.

## Dependencies
Direct dependencies are `linux/randomize_kstack.h`, `linux/user-return-notifier.h`, `asm/nospec-branch.h`, `asm/io_bitmap.h`, `asm/fpu/api.h`, `asm/fred.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to entry/exit path support.

## Risks
Because consumers often expand this header in assembly or other low-level contexts, even small mistakes can spread widely and become hard to diagnose.

## Test/Build Signals
Relevant signals are compile-time coupling to 6 include(s), 4 macro/constant definition(s), header size of about 101 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
