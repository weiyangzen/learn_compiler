# Research: sources/linux/arch/loongarch/include/asm/asm.h

## Purpose
This header defines common assembly convenience macros for LoongArch. It standardizes register-size-dependent load/store/add/sub names, prefetch support, stack alignment, and integer operation naming for hand-written assembly.

## Important APIs/Data Structures
Important macros include `PREF`, `PREFX`, `STACK_ALIGN`, `SZREG`, `REG_L`, `REG_S`, `REG_ADD`, `REG_SUB`, and the integer-width helpers `INT_ADD`, `INT_ADDI`, `INT_SUB`, `INT_L`, `INT_S`, `INT_SLLI`, and related shift forms. The macros adapt automatically to 32-bit versus 64-bit builds and optional prefetch support.

## Control Flow
There is no runtime control flow, but preprocessor conditionals choose different instruction mnemonics based on `CONFIG_CPU_HAS_PREFETCH`, `__loongarch64`, and integer size. That selection lets the same assembly source remain portable across LoongArch variants.

## Dependencies
The file is mostly self-contained but depends on configuration and compiler predefined macros for bitness and feature detection. It is a foundational dependency for more advanced assembly helper headers like `alternative-asm.h` and `asmmacro.h`.

## Integration Points
Any LoongArch assembly source can use these macros, and the listed `alternative-asm.h` header includes it directly. The register-size abstractions here also align with atomic and context-save code elsewhere in the architecture.

## Risks
A wrong mnemonic mapping here would systematically corrupt assembly code across the architecture. Since many higher-level macros build on these primitives, regressions can cascade widely from a small edit.

## Test/Build Signals
The direct signal is successful assembly of files that use these macros under both 32-bit and 64-bit configurations. Runtime validation comes indirectly from the correctness of all architecture assembly routines built on top of them.
