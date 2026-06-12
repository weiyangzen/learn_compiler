# Research: sources/linux/arch/x86/um/shared/sysdep/stub_64.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: stub_syscall0, stub_syscall1, stub_syscall2, trap_myself, stub_seccomp_restore_state, __SYSDEP_STUB_H, STUB_MMAP_NR, MMAP_OFFSET, __syscall_clobber, __syscall
- Preprocessor-visible definitions include: __SYSDEP_STUB_H, STUB_MMAP_NR, MMAP_OFFSET, __syscall_clobber, __syscall, stub_start
- Exposed or relied-on interfaces are informed by includes such as: stddef.h, sysdep/ptrace_user.h, generated/asm-offsets.h, linux/stddef.h, asm/prctl.h

## Control Flow
- Consumers typically include the header and then use symbols such as: stub_syscall0, stub_syscall1, stub_syscall2, trap_myself, stub_seccomp_restore_state, __SYSDEP_STUB_H

## Dependencies
- Direct includes: stddef.h, sysdep/ptrace_user.h, generated/asm-offsets.h, linux/stddef.h, asm/prctl.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
