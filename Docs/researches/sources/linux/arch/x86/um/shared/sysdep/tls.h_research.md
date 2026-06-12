# Research: sources/linux/arch/x86/um/shared/sysdep/tls.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: _SYSDEP_TLS_H, GDT_ENTRY_TLS_MIN_I386, GDT_ENTRY_TLS_MIN_X86_64
- Preprocessor-visible definitions include: _SYSDEP_TLS_H, GDT_ENTRY_TLS_MIN_I386, GDT_ENTRY_TLS_MIN_X86_64

## Control Flow
- Header flow is compile-time selection across __i386__, __x86_64__, __UM_HOST__.
- Consumers typically include the header and then use symbols such as: _SYSDEP_TLS_H, GDT_ENTRY_TLS_MIN_I386, GDT_ENTRY_TLS_MIN_X86_64

## Dependencies
- Dependencies are minimal or expressed implicitly by architecture-local headers and build context.

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Build behavior varies by architecture guards: __i386__, __x86_64__
