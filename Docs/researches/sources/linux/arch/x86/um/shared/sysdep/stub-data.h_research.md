# Research: sources/linux/arch/x86/um/shared/sysdep/stub-data.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: __ARCH_STUB_DATA_H, STUB_SYNC_FS_BASE, STUB_SYNC_GS_BASE
- Preprocessor-visible definitions include: __ARCH_STUB_DATA_H, STUB_SYNC_FS_BASE, STUB_SYNC_GS_BASE
- Exposed or relied-on interfaces are informed by includes such as: generated/asm-offsets.h, asm/ldt.h

## Control Flow
- Header flow is compile-time selection across __i386__.
- Consumers typically include the header and then use symbols such as: __ARCH_STUB_DATA_H, STUB_SYNC_FS_BASE, STUB_SYNC_GS_BASE

## Dependencies
- Direct includes: generated/asm-offsets.h, asm/ldt.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Build behavior varies by architecture guards: __i386__
