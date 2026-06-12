# Research: sources/linux/arch/powerpc/include/asm/mmu.h

## Purpose
Defines the PowerPC MMU feature bit taxonomy and the helper API used to query those features early and at runtime. It is the central header for distinguishing MMU families and optional capabilities such as KUAP, radix, pkeys, large pages, and TLB invalidation behavior.

## Important APIs/Data Structures
Important pieces include the `MMU_FTR_*` bit definitions, the composite feature sets like `MMU_FTRS_POWER*`, `MMU_FTRS_POSSIBLE`, `MMU_FTRS_ALWAYS`, and the query helpers `early_mmu_has_feature()` and `mmu_has_feature()`. The file also establishes `pgtable_t` and ties into jump-label-backed feature keys when `CONFIG_JUMP_LABEL_FEATURE_CHECKS` is enabled.

## Control Flow
Control flow is partly compile-time and partly runtime. Preprocessor logic builds the possible/always feature masks from configuration, early boot can call `early_mmu_has_feature()`, and later code may use jump-label-accelerated `mmu_has_feature()` once feature keys are initialized.

## Dependencies
Dependencies include CPU specification tables, page types, bug helpers, jump labels, and architecture-specific subordinate MMU headers selected by configuration. The runtime query path depends on `cur_cpu_spec->mmu_features` and possibly `mmu_feature_keys`.

## Integration Points
This header integrates with nearly every MMU-sensitive subsystem: KUAP/KUEP, page-table formats, TLB invalidation, secure guest support, and many low-level assembly conditionals consume these feature flags.

## Risks
Risk is high because these bits act like a global capability ABI. Incorrectly classifying a CPU feature can misconfigure MMU operations system-wide. The staged early/runtime query model also means callers must know whether jump labels are initialized yet.

## Test/Build Signals
Build signals should cover radix-only, hash-only, BookE, 8xx, 44x/47x, KUAP, and pkey configurations. Runtime validation should include early boot feature detection, post-init jump-label queries, and representative MMU behavior gated by the declared feature bits.
