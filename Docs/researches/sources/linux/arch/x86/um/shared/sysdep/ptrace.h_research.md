# Research: sources/linux/arch/x86/um/shared/sysdep/ptrace.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: __SYSDEP_X86_PTRACE_H, MAX_REG_OFFSET, MAX_REG_NR, REGS_IP, REGS_SP, REGS_EFLAGS, REGS_AX, REGS_BX, REGS_CX, REGS_DX
- Preprocessor-visible definitions include: __SYSDEP_X86_PTRACE_H, MAX_REG_OFFSET, MAX_REG_NR, REGS_IP, REGS_SP, REGS_EFLAGS, REGS_AX, REGS_BX, REGS_CX, REGS_DX
- Exposed or relied-on interfaces are informed by includes such as: generated/user_constants.h, sysdep/faultinfo.h, ptrace_32.h, ptrace_64.h

## Control Flow
- Header flow is compile-time selection across __i386__.
- Consumers typically include the header and then use symbols such as: __SYSDEP_X86_PTRACE_H, MAX_REG_OFFSET, MAX_REG_NR, REGS_IP, REGS_SP, REGS_EFLAGS

## Dependencies
- Direct includes: generated/user_constants.h, sysdep/faultinfo.h, ptrace_32.h, ptrace_64.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Build behavior varies by architecture guards: __i386__
