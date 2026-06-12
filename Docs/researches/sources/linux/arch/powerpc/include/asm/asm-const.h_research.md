# Research: sources/linux/arch/powerpc/include/asm/asm-const.h

## Purpose
Bridges assembly and C preprocessing around literal constants and stringification. It gives PowerPC headers a consistent way to write constants that are valid in both assembler and C contexts.

## Important APIs/Data Structures
The important macros are `stringify_in_c(...)` and `ASM_CONST(x)`, with different definitions for `__ASSEMBLER__` and C compilation. The C side uses `__ASM_CONST(x)` to append `UL` while the assembler side preserves raw tokens.

## Control Flow
Control flow is purely preprocessor-based: assembler mode leaves tokens untouched, while C mode stringifies variadic tokens with a trailing space and widens constants to unsigned-long form.

## Dependencies
Depends only on the preprocessor environment. It is used by many other asm headers that need identical source text to serve both inline asm and `.S` files.

## Integration Points
This header sits underneath barrier, MMU, and page-table macro definitions that emit opcodes or architectural constants. It prevents duplicated literal definitions across C and assembly.

## Risks
Small macro changes can cascade into malformed asm strings or constant-width issues. Because many users concatenate these macros into inline asm, whitespace and tokenization details matter.

## Test/Build Signals
Build signal is successful preprocessing/assembly of low-level headers and `.S` files that use `ASM_CONST` and `stringify_in_c`. There is no direct runtime signal beyond the correctness of the emitted code.
