# Research: sources/linux/arch/x86/um/shared/sysdep/faultinfo_64.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: __FAULTINFO_X86_64_H, FAULT_WRITE, FAULT_ADDRESS, SEGV_IS_FIXABLE, PTRACE_FULL_FAULTINFO, ___backtrack_faulted
- Preprocessor-visible definitions include: __FAULTINFO_X86_64_H, FAULT_WRITE, FAULT_ADDRESS, SEGV_IS_FIXABLE, PTRACE_FULL_FAULTINFO, ___backtrack_faulted

## Control Flow
- Consumers typically include the header and then use symbols such as: __FAULTINFO_X86_64_H, FAULT_WRITE, FAULT_ADDRESS, SEGV_IS_FIXABLE, PTRACE_FULL_FAULTINFO, ___backtrack_faulted

## Dependencies
- Dependencies are minimal or expressed implicitly by architecture-local headers and build context.

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
