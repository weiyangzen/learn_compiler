# Research: sources/linux/arch/microblaze/include/asm/string.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/string.h`. It acts as a contract consumed by C or assembly code in the same architecture area.

## Important APIs/Data Structures
Macro surface: _ASM_MICROBLAZE_STRING_H, __HAVE_ARCH_MEMSET, __HAVE_ARCH_MEMCPY, __HAVE_ARCH_MEMMOVE.

## Control Flow
Compile-time flow is shaped by macros like _ASM_MICROBLAZE_STRING_H, __HAVE_ARCH_MEMSET, __HAVE_ARCH_MEMCPY, __HAVE_ARCH_MEMMOVE, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Externally provided symbols referenced here: extern void *memset(void *, int, __kernel_size_t), extern void *memcpy(void *, const void *, __kernel_size_t), extern void *memmove(void *, const void *, __kernel_size_t). Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its integration point is inclusion: translation units pull this header in to inherit architecture constants or generated definitions.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
