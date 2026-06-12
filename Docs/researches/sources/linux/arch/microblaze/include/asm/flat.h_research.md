# Research: sources/linux/arch/microblaze/include/asm/flat.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/flat.h`. It acts as a contract consumed by C or assembly code in the same architecture area. uClinux flat-format executables

## Important APIs/Data Structures
Declared entry points/helpers: put_unaligned, flat_put_addr_at_rp. Macro surface: _ASM_MICROBLAZE_FLAT_H, flat_get_relocate_addr.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as put_unaligned, flat_put_addr_at_rp. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_FLAT_H, flat_get_relocate_addr, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/unaligned.h>. Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably put_unaligned, flat_put_addr_at_rp.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
