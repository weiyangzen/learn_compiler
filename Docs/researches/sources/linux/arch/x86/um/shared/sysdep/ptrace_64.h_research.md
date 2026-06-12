# Research: sources/linux/arch/x86/um/shared/sysdep/ptrace_64.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: __SYSDEP_X86_64_PTRACE_H, REGS_R8, REGS_R9, REGS_R10, REGS_R11, REGS_R12, REGS_R13, REGS_R14, REGS_R15, HOST_FS_BASE
- Preprocessor-visible definitions include: __SYSDEP_X86_64_PTRACE_H, REGS_R8, REGS_R9, REGS_R10, REGS_R11, REGS_R12, REGS_R13, REGS_R14, REGS_R15, HOST_FS_BASE

## Control Flow
- Consumers typically include the header and then use symbols such as: __SYSDEP_X86_64_PTRACE_H, REGS_R8, REGS_R9, REGS_R10, REGS_R11, REGS_R12

## Dependencies
- Dependencies are minimal or expressed implicitly by architecture-local headers and build context.

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
