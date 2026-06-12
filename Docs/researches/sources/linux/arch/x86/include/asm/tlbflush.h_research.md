# Research: sources/linux/arch/x86/include/asm/tlbflush.h

## Purpose
Provides a declaration-heavy architecture header for TLB invalidation state and helpers. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `tlb_context`, `tlb_state`, `mm_struct`, `tlb_state_shared`, `flush_tlb_info`
- Functions/helpers surfaced here: `__flush_tlb_all`, `cr4_update_irqsoff`, `cr4_read_shadow`, `nmi_uaccess_okay`, `initialize_tlbstate_and_flush`, `flush_tlb_local`, `flush_tlb_one_user`, `flush_tlb_one_kernel`, `mm_free_global_asid`, `flush_tlb_all`, `flush_tlb_kernel_range`, `arch_tlbbatch_flush`, ...
- Notable macros/constants: `_ASM_X86_TLBFLUSH_H`, `TLB_FLUSH_ALL`, `TLB_GENERATION_INVALID`, `TLB_NR_DYN_ASIDS`, `LOADED_MM_SWITCHING`, `enter_lazy_tlb`, `nmi_uaccess_okay`, `flush_tlb_mm`, `flush_tlb_range`, `pte_needs_flush`, `huge_pmd_needs_flush`
- External variables/state: `mmu_cr4_features`, `trampoline_cr4_features`, `invlpgb_count_max`

## Control Flow
The header exposes entry points such as `__flush_tlb_all`, `cr4_update_irqsoff`, `cr4_read_shadow`, `nmi_uaccess_okay`, `initialize_tlbstate_and_flush` that other x86 code calls as part of its runtime path. Inline helpers like `cr4_set_bits_irqsoff`, `cr4_clear_bits_irqsoff`, `cr4_set_bits`, `cr4_clear_bits`, `enter_lazy_tlb` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_TLBFLUSH_H`, `TLB_FLUSH_ALL`, `TLB_GENERATION_INVALID`, `TLB_NR_DYN_ASIDS` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/mm_types.h`, `linux/mmu_notifier.h`, `linux/sched.h`, `asm/barrier.h`, `asm/processor.h`, `asm/cpufeature.h`, `asm/special_insns.h`, `asm/smp.h`, `asm/invpcid.h`, `asm/pti.h`, ...
- Data/type definitions referenced directly: `tlb_context`, `tlb_state`, `mm_struct`, `tlb_state_shared`, `flush_tlb_info`
- External state surfaced here: `mmu_cr4_features`, `trampoline_cr4_features`, `invlpgb_count_max`

## Integration Points
- Acts as the call boundary for implementation units that provide `__flush_tlb_all`, `cr4_update_irqsoff`, `cr4_read_shadow`, `nmi_uaccess_okay`.
- Shares global architecture state such as `mmu_cr4_features`, `trampoline_cr4_features`, `invlpgb_count_max` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `tlb_context`, `tlb_state`, `mm_struct`, `tlb_state_shared`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere tlbflush.h is included.
- Link/build signal: providers and callers of `__flush_tlb_all`, `cr4_update_irqsoff`, `cr4_read_shadow`, `nmi_uaccess_okay` must still agree on prototypes and calling convention.
- Concurrency signal: SMP stress, lockdep, or MM/TLB-heavy workloads are where semantic regressions usually appear.
