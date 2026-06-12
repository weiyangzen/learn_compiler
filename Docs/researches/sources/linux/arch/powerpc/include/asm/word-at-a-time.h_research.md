# Research: sources/linux/arch/powerpc/include/asm/word-at-a-time.h

## Purpose
Implements PowerPC-optimized word-at-a-time byte scanning primitives used by generic string and memory helpers.

## Important APIs/Data Structures
- Key macros: _ASM_WORD_AT_A_TIME_H, WORD_AT_A_TIME_CONSTANTS, create_zero_mask(mask), WORD_AT_A_TIME_CONSTANTS, WORD_AT_A_TIME_CONSTANTS, zero_bytemask(mask), FIXUP_SECTION
- Declared types: struct word_at_a_time, struct word_at_a_time, struct word_at_a_time
- Exported declarations: asm (PPC_CNTLZL "%0,%1" : "=r" (leading_zero_bits) : "r" (mask));; asm("cmpb %0,%1,%2" : "=r" (ret) : "r" (a), "r" (zero));; return count_masked_bytes(mask);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <linux/bitops.h>, #include <linux/wordpart.h>, #include <asm/asm-compat.h>, #include <asm/extable.h>
- Notable compile-time symbols: _ASM_WORD_AT_A_TIME_H, WORD_AT_A_TIME_CONSTANTS, create_zero_mask(mask), WORD_AT_A_TIME_CONSTANTS, WORD_AT_A_TIME_CONSTANTS, zero_bytemask(mask), FIXUP_SECTION

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <linux/bitops.h>, #include <linux/wordpart.h>, #include <asm/asm-compat.h>, #include <asm/extable.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
