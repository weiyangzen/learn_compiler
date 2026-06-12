# Research: sources/linux/arch/x86/um/shared/sysdep/ptrace_32.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: __SYSDEP_I386_PTRACE_H, UPT_SYSCALL_ARG1, UPT_SYSCALL_ARG2, UPT_SYSCALL_ARG3, UPT_SYSCALL_ARG4, UPT_SYSCALL_ARG5, UPT_SYSCALL_ARG6
- Preprocessor-visible definitions include: __SYSDEP_I386_PTRACE_H, UPT_SYSCALL_ARG1, UPT_SYSCALL_ARG2, UPT_SYSCALL_ARG3, UPT_SYSCALL_ARG4, UPT_SYSCALL_ARG5, UPT_SYSCALL_ARG6

## Control Flow
- Consumers typically include the header and then use symbols such as: __SYSDEP_I386_PTRACE_H, UPT_SYSCALL_ARG1, UPT_SYSCALL_ARG2, UPT_SYSCALL_ARG3, UPT_SYSCALL_ARG4, UPT_SYSCALL_ARG5

## Dependencies
- Dependencies are minimal or expressed implicitly by architecture-local headers and build context.

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
