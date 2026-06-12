# Research: sources/linux/arch/arm/include/asm/exception.h

## Purpose
Annotations for marking C functions as exception handlers. level exception entry code and not any intervening C code.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASM_ARM_EXCEPTION_H`, `__exception_irq_entry`.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- Direct includes are `linux/interrupt.h`.

## Integration Points
- Integration is in privileged control paths such as exceptions, interrupts, tracing, debugging, or virtualization handoff.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `__ASM_ARM_EXCEPTION_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
