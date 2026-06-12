# Research: sources/linux/arch/x86/um/shared/sysdep/faultinfo.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Exposed or relied-on interfaces are informed by includes such as: faultinfo_32.h, faultinfo_64.h

## Control Flow
- Header flow is compile-time selection across __i386__.

## Dependencies
- Direct includes: faultinfo_32.h, faultinfo_64.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Build behavior varies by architecture guards: __i386__
