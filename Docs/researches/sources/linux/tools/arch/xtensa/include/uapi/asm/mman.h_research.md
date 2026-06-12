# Research: sources/linux/tools/arch/xtensa/include/uapi/asm/mman.h

## Purpose
This tools UAPI header defines Xtensa memory-management constants needed by tools, especially perf-related code, without relying on missing architecture UAPI values from the host environment.

## Important APIs/Data Structures
The file is a constant map for `MADV_*`, `MAP_*`, and `PROT_*` values on Xtensa. It also defines fallback values for constants absent on Xtensa but expected by generic tools: `MADV_HWPOISON`, `MADV_SOFT_OFFLINE`, `MAP_32BIT`, and `MAP_UNINITIALIZED`.

## Control Flow
There is no control flow. The preprocessor include guard `TOOLS_ARCH_XTENSA_UAPI_ASM_MMAN_FIX_H` ensures the definitions are applied once.

## Dependencies
The constants must match Xtensa Linux UAPI ABI values. Consumers depend on these macros being available when compiling tools code that tests or prints memory advice, mapping, and protection flags.

## Integration Points
The header integrates through tools architecture include paths, replacing or supplementing `<asm/mman.h>` for Xtensa builds. The explicit comments mention perf, so perf tooling is a likely consumer.

## Risks
Numeric ABI drift would be serious: wrong `MAP_*`, `PROT_*`, or `MADV_*` values can make tools decode or request memory behavior incorrectly. The fake zero-valued `MAP_32BIT` and `MAP_UNINITIALIZED` keep generic code compiling but can hide unsupported semantics if used as real flags.

## Test/Build Signals
Successful tools builds on Xtensa are the primary signal. Useful validation is comparison against current kernel Xtensa UAPI headers and compile coverage for generic tools code paths that reference the fallback constants.
