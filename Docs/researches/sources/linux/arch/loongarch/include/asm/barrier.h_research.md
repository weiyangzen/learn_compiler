# Research: sources/linux/arch/loongarch/include/asm/barrier.h

## Purpose
Defines the LoongArch-side contract for LoongArch memory ordering. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: DBAR, crwrw, cr_r_, c_w_w, orwrw, or_r_, o_w_w, orw_w, or_rw, c_sync
- functions/hooks: array_index_mask_nospec, compiletime_assert_atomic_type, ldacq_mb, strel_mb, WRITE_ONCE, __smp_mb
- inline ISA operations: read, dbar, sltu, sub.w, sub.d, amswap_db.w, amswap_db.d

## Control Flow
Inline helpers issue LoongArch instructions directly (read, dbar, sltu, sub.w, sub.d, amswap_db.w), so call flow stays short: the caller passes register or memory operands, the helper emits one or more ISA operations, and the result is returned immediately.

## Dependencies
- includes: <asm-generic/barrier.h>
- configuration toggles referenced directly: CONFIG_SMP

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
The main risk is silent concurrency breakage. Ordering hints, retry loops, or per-CPU assumptions that are slightly wrong can pass build-time checks but fail under SMP contention.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_SMP. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
