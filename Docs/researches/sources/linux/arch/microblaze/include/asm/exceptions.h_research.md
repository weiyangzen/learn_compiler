# Research: sources/linux/arch/microblaze/include/asm/exceptions.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/exceptions.h`. It acts as a contract consumed by C or assembly code in the same architecture area. Preliminary support for HW exception handing for Microblaze

## Important APIs/Data Structures
Declared entry points/helpers: sw_exception, bad_page_fault, die, _exception. Macro surface: _ASM_MICROBLAZE_EXCEPTIONS_H, HWEX_MSR_BIT, __enable_hw_exceptions, __disable_hw_exceptions.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as sw_exception, bad_page_fault, die, _exception. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_EXCEPTIONS_H, HWEX_MSR_BIT, __enable_hw_exceptions, __disable_hw_exceptions, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably sw_exception, bad_page_fault, die, _exception.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
