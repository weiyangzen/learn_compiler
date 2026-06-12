# Research: sources/linux/arch/powerpc/include/asm/cputable.h

## Purpose
Defines the central PowerPC CPU description model, CPU/MMU/firmware feature bit namespaces, and the interfaces for CPU identification and feature fixups.

## Important APIs/data structures
The core data structure is `struct cpu_spec`, which carries PVR match fields, feature masks, cache geometry, PMU type, setup/restore hooks, platform string, and machine-check callbacks. Important functions are `identify_cpu()`, `set_cur_cpu_spec()`, `identify_cpu_name()`, `do_feature_fixups()`, and `cpu_feature_keys_init()`. The file also defines the large `CPU_FTR_*` namespace and build-dependent aggregate masks like `CPU_FTR_COMMON`, `CPU_FTRS_POSSIBLE`, and `CPU_FTRS_ALWAYS`.

## Control flow
Boot code matches a CPU by `(PVR & pvr_mask) == pvr_value`, sets `cur_cpu_spec`, runs setup hooks, and later applies feature fixups against emitted fixup tables. Runtime code then consults `cur_cpu_spec` for hardware capability and user-exposed ISA properties.

## Dependencies
Depends on `linux/types.h`, `uapi/asm/cputable.h`, `asm/asm-const.h`, and many config symbols that specialize feature availability for 32-bit, 64-bit, Altivec, VSX, SPE, TM, and platform class.

## Integration points
This header is foundational: CPU feature checks, ELF hwcaps, DCR paths, entry code, machine-check handling, and module feature matching all flow through it.

## Risks
Feature masks and setup hooks are global contracts. Any mismatch between `cpu_spec` entries, setup functions, and emitted fixup tables can misselect instruction sequences or expose wrong capabilities to userspace.

## Test/build signals
Build signals include broad inclusion across arch code and compile-time feature mask generation. Runtime confidence comes from correct CPU identification, hwcap exposure, and feature-dependent code paths across supported processors.
