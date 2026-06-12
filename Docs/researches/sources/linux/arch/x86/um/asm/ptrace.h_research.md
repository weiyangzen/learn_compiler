# Research: sources/linux/arch/x86/um/asm/ptrace.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: regs_return_value, __UM_X86_PTRACE_H, __FRAME_OFFSETS, user_mode, PT_REGS_AX, PT_REGS_BX, PT_REGS_CX, PT_REGS_DX, PT_REGS_SI, PT_REGS_DI
- Preprocessor-visible definitions include: __UM_X86_PTRACE_H, __FRAME_OFFSETS, user_mode, PT_REGS_AX, PT_REGS_BX, PT_REGS_CX, PT_REGS_DX, PT_REGS_SI, PT_REGS_DI, PT_REGS_BP
- Exposed or relied-on interfaces are informed by includes such as: linux/compiler.h, asm/ptrace-generic.h, asm/errno.h

## Control Flow
- Consumers typically include the header and then use symbols such as: regs_return_value, __UM_X86_PTRACE_H, __FRAME_OFFSETS, user_mode, PT_REGS_AX, PT_REGS_BX

## Dependencies
- Direct includes: linux/compiler.h, asm/ptrace-generic.h, asm/errno.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Compile-time gating references config symbols such as: CONFIG_X86_32
