# Research: sources/linux/arch/x86/um/asm/processor_32.h

## Purpose
- Defines compile-time interfaces, constants, or type contracts consumed by adjacent x86 code.

## Important APIs/Data Structures
- Key local symbols: arch_flush_thread, __UM_PROCESSOR_I386_H, INIT_ARCH_THREAD, STACKSLOTS_PER_LINE, current_sp, current_bp
- Preprocessor-visible definitions include: __UM_PROCESSOR_I386_H, INIT_ARCH_THREAD, STACKSLOTS_PER_LINE, current_sp, current_bp
- Exposed or relied-on interfaces are informed by includes such as: linux/string.h, asm/segment.h, asm/ldt.h

## Control Flow
- Consumers typically include the header and then use symbols such as: arch_flush_thread, __UM_PROCESSOR_I386_H, INIT_ARCH_THREAD, STACKSLOTS_PER_LINE, current_sp, current_bp

## Dependencies
- Direct includes: linux/string.h, asm/segment.h, asm/ldt.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Its integration surface is inclusion by companion source files that rely on the declared macros, types, or prototypes.

## Risks
- Incorrect constants, ABI structs, or conditional compilation can create subtle cross-architecture mismatches at compile time or runtime.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
