# Research: sources/linux/arch/microblaze/include/asm/delay.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/delay.h`. It acts as a contract consumed by C or assembly code in the same architecture area.

## Important APIs/Data Structures
Declared entry points/helpers: __delay, __bad_udelay, __bad_ndelay, __udelay. Macro surface: _ASM_MICROBLAZE_DELAY_H, __MAX_UDELAY, __MAX_NDELAY, udelay, ndelay, muldiv.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as __delay, __bad_udelay, __bad_ndelay, __udelay. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_DELAY_H, __MAX_UDELAY, __MAX_NDELAY, udelay, ndelay, muldiv, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/param.h>. Externally provided symbols referenced here: extern unsigned long loops_per_jiffy, extern void __bad_udelay(void);		/* deliberately undefined */, extern void __bad_ndelay(void);		/* deliberately undefined */. Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably __delay, __bad_udelay, __bad_ndelay, __udelay.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
