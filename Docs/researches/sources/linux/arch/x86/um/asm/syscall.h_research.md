# Research: sources/linux/arch/x86/um/asm/syscall.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: syscall_get_arch, __UM_ASM_SYSCALL_H
- Preprocessor-visible definitions include: __UM_ASM_SYSCALL_H
- Exposed or relied-on interfaces are informed by includes such as: asm/syscall-generic.h, uapi/linux/audit.h

## Control Flow
- Consumers typically include the header and then use symbols such as: syscall_get_arch, __UM_ASM_SYSCALL_H

## Dependencies
- Direct includes: asm/syscall-generic.h, uapi/linux/audit.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Compile-time gating references config symbols such as: CONFIG_X86_32
