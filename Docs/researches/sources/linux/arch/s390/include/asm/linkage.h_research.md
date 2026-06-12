# Research: sources/linux/arch/s390/include/asm/linkage.h

## Purpose
Provides the s390 function-alignment assembler fragment shared by low-level code generation.

## Important APIs/data structures
Defines `__ALIGN` as `.balign CONFIG_FUNCTION_ALIGNMENT, 0x07` and `__ALIGN_STR` as its stringified form.

## Control flow
No runtime flow exists. Assemblers and macros include this header to stamp consistent function alignment directives into generated code.

## Dependencies
Depends on `linux/stringify.h` and `CONFIG_FUNCTION_ALIGNMENT`.

## Integration points
Used by assembly/linkage helpers across s390 whenever code symbols need architecture-standard alignment.

## Risks
Changing alignment policy affects code size, branch layout, and potentially hotpatch/tracing assumptions. Even this tiny header participates in global code generation behavior.

## Test/build signals
Signals are successful assembly and expected function alignment in produced objects. There is no runtime API to test directly.
