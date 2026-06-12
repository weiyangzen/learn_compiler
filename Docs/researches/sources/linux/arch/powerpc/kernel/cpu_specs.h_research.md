# Research: sources/linux/arch/powerpc/kernel/cpu_specs.h

## Purpose
Acts as a configuration-driven aggregator that selects exactly one or more architecture-specific CPU specification tables for the current PowerPC kernel build.

## Important APIs/data structures
- No functions are defined here.
- The key data structure is the `cpu_specs[]` table supplied by included headers such as `cpu_specs_book3s_64.h` or `cpu_specs_44x.h`.
- Selection is controlled entirely by `CONFIG_PPC_*` and related Kconfig symbols.

## Control flow
- Preprocessor conditionals choose which platform-specific header contributes the concrete `cpu_specs[]` definition.
- The resulting translation unit inclusion is consumed by `cputable.c`.

## Dependencies
- Depends on architecture Kconfig symbols including `CONFIG_PPC_47x`, `CONFIG_44x`, `CONFIG_PPC_8xx`, `CONFIG_PPC_E500MC`, `CONFIG_PPC_85xx`, `CONFIG_PPC_BOOK3S_32`, and `CONFIG_PPC_BOOK3S_64`.

## Integration points
- Included directly by `cputable.c`.
- Binds the generic CPU identification code to the right table of `struct cpu_spec` entries for the configured sub-architecture.

## Risks
- Misconfigured include guards or mutually incompatible Kconfig selections would produce conflicting `cpu_specs[]` definitions or missing CPU tables.
- Because the selection happens at preprocess time, mistakes are caught only by build failures or incorrect runtime CPU matching.

## Test/build signals
- Primary build signal is successful compilation of `cputable.c` with exactly one visible `cpu_specs[]` array definition.
- Runtime signal is `identify_cpu()` matching a valid `pvr_mask/pvr_value` entry for the configured platform family.
