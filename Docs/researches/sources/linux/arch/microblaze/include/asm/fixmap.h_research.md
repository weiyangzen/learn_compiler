# Research: sources/linux/arch/microblaze/include/asm/fixmap.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/fixmap.h`. It acts as a contract consumed by C or assembly code in the same architecture area. fixmap.h: compile-time virtual memory allocation Port to powerpc added by Kumar Gala Port to Microblaze

## Important APIs/Data Structures
Primary declared types: fixed_addresses. Macro surface: _ASM_FIXMAP_H, FIXADDR_TOP, __FIXADDR_SIZE, FIXADDR_START, FIXMAP_PAGE_NOCACHE.

## Control Flow
Compile-time flow is shaped by macros like _ASM_FIXMAP_H, FIXADDR_TOP, __FIXADDR_SIZE, FIXADDR_START, FIXMAP_PAGE_NOCACHE, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/kernel.h>, #include <asm/page.h>, #include <linux/threads.h>, #include <asm/kmap_size.h>, #include <asm-generic/fixmap.h>. Externally provided symbols referenced here: extern void __set_fixmap(enum fixed_addresses idx,. Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its integration point is inclusion: translation units pull this header in to inherit architecture constants or generated definitions.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
