# Research: sources/linux/arch/powerpc/include/asm/security_features.h

## Purpose
Bit definitions and helpers for PowerPC speculative-execution and cache-flush mitigation capabilities. The header comment frames it as Security related feature bit definitions These are bit flags Features indicating support for Spectre/Meltdown mitigations.

## Important APIs/Data Structures
Key callable entry points include `setup_stf_barrier`, `do_stf_barrier_fixups`, `setup_count_cache_flush`, `security_ftr_set`, `security_ftr_clear`, `security_ftr_enabled`, `stf_barrier_type_get`. Important data structures or enums include `stf_barrier_type`. Important compile-time constants/macros include `_ASM_POWERPC_SECURITY_FEATURES_H`, `SEC_FTR_L1D_FLUSH_ORI30`, `SEC_FTR_L1D_FLUSH_TRIG2`, `SEC_FTR_SPEC_BAR_ORI31`, `SEC_FTR_BCCTRL_SERIALISED`, `SEC_FTR_L1D_THREAD_PRIV`, `SEC_FTR_COUNT_CACHE_DISABLED`, `SEC_FTR_BCCTR_FLUSH_ASSIST`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `setup_stf_barrier`, `do_stf_barrier_fixups`, `setup_count_cache_flush`, `security_ftr_set`, `security_ftr_clear`, `security_ftr_enabled`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Conditional compilation is visibly shaped by `CONFIG_PPC_BOOK3S_64`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `setup_stf_barrier`, `do_stf_barrier_fixups`, `setup_count_cache_flush`, `security_ftr_set`, `security_ftr_clear`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_BOOK3S_64`. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `setup_stf_barrier`, `do_stf_barrier_fixups`, `setup_count_cache_flush`, `security_ftr_set`.
