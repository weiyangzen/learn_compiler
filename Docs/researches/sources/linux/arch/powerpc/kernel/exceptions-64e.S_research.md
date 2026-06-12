# Research: sources/linux/arch/powerpc/kernel/exceptions-64e.S

## Purpose
This file implements low-level 64-bit Book3E exception entry, exception return, interrupt vector layout, early TLB setup, and secondary-core/thread bring-up support. It is the assembly backbone for Book3E trap handling on powerpc64 systems that do not use the Book3S server exception model.

## Important APIs/Data Structures
- `special_reg_save` and `ret_from_level_except` save and restore additional SPR state needed when critical, machine-check, debug, or nested TLB-related exceptions interrupt kernel execution.
- `ret_from_crit_except` and `ret_from_mc_except` wrap `ret_from_level_except` and finish with `rfci` or `rfmci`.
- Macro families such as `EXCEPTION_PROLOG`, `EXCEPTION_COMMON_LVL`, `MASKABLE_EXCEPTION`, and `EXCEPTION_STUB` generate most vector entry code.
- PACA save areas (`PACA_EXGEN`, `PACA_EXCRIT`, `PACA_EXMC`, `PACA_EXDBG`) are the central per-CPU data structures for scratch register preservation before a full stack frame exists.
- `interrupt_base_book3e` defines the Book3E vector table, with IVOR setup helpers later mapping architected exception numbers onto these offsets.
- `initial_tlb_book3e`, `start_initialization_book3e`, `book3e_secondary_core_init`, `init_core_book3e`, and `init_thread_book3e` provide early MMU/vector initialization and SMP bring-up hooks.
- `__setup_base_ivors`, `setup_altivec_ivors`, `setup_perfmon_ivor`, `setup_doorbell_ivors`, `setup_ehv_ivors`, and `setup_lrat_ivor` export vector programming helpers for higher-level boot code.

## Control Flow
- Entry begins at per-vector stubs under `interrupt_base_book3e`, each branching to a named handler body.
- Generated prolog code immediately swaps scratch registers, loads PACA, snapshots CR/SRR state, optionally invokes KVM hooks, selects the right kernel or special stack, and rejects obviously bad stack pointers.
- `EXCEPTION_COMMON_*` then materializes a full `pt_regs`-style interrupt frame on the stack, restores original scratch values from PACA, saves non-volatile GPRs, records trap metadata, and prepares `r3` as the `pt_regs` pointer.
- Individual handlers either call C entry points such as `unknown_nmi_exception`, `do_page_fault`, `alignment_exception`, or generic interrupt handlers, then branch to the relevant return path.
- Maskable interrupts can divert early to `masked_interrupt_book3e_*` helpers when the PACA software interrupt mask says delivery must be deferred.
- Special-level exceptions use `special_reg_save` on entry and `ret_from_level_except` on exit so nested misses and extra SPR state are repaired before the final `rfci`/`rfmci`.
- Early boot reaches `start_initialization_book3e`, which establishes a linear TLB mapping at `PAGE_OFFSET`, initializes per-core IVPR state, disables timers/interrupts for the thread, and returns to common boot code in [head_64.S](/home/sansha-2/Github/learn_compiler/sources/linux/arch/powerpc/kernel/head_64.S).
- Secondary CPUs/threads enter through `book3e_secondary_core_init*` and `book3e_secondary_thread_init`, reusing the same TLB/vector initialization logic.

## Dependencies
- Header dependencies include `asm/exception-64e.h`, `asm/ppc_asm.h`, `asm/asm-offsets.h`, `asm/cputable.h`, `asm/hw_irq.h`, `asm/kvm_asm.h`, `asm/kvm_booke_hv_asm.h`, and `asm/feature-fixups.h`.
- The code depends heavily on PACA layout constants, `pt_regs` offsets, SPR definitions, and feature-fixup macros to specialize for CPU capabilities such as embedded hypervisor support.
- C handlers like `do_page_fault`, `alignment_exception`, `unknown_nmi_exception`, and `kernel_bad_stack` are external integration points that complete higher-level fault handling.

## Integration Points
- Included or reached from the 64-bit boot path in [head_64.S](/home/sansha-2/Github/learn_compiler/sources/linux/arch/powerpc/kernel/head_64.S) for Book3E builds.
- Feeds standard powerpc interrupt handling by constructing the stack/register contract expected by generic C handlers.
- Exposes IVOR setup helpers used during platform CPU initialization.
- Integrates with KVM via `DO_KVM` in exception prologs and with CPU feature patching through `BEGIN_FTR_SECTION` blocks.

## Risks
- This code is extremely layout-sensitive: vector offsets, PACA offsets, and stack-frame structure must stay synchronized with headers and MMU patch sites.
- Comments explicitly note incomplete support for some nested special exceptions and type-specific bad-stack handling, so unusual nesting paths are a maintenance hazard.
- `initial_tlb_book3e` contains special cases for HES vs non-HES hardware and even an A2 erratum workaround path; subtle MMU regressions are plausible when changing it.
- The file mixes boot-time code, trap-time code, and SCOM-replayed instruction ranges (`a2_tlbinit_code_start` to `_end`), so control-flow changes can break secondary bring-up without obvious compile failures.

## Test/Build Signals
- Build-time signals are mainly architectural: the file is compiled for powerpc64 Book3E configurations and relies on many `CONFIG_PPC_BOOK3E_64`, `CONFIG_SMP`, and feature-fixup conditionals.
- Successful integration requires matching generated offsets from `asm-offsets.h` and correct assembly inclusion from the 64-bit head code.
- Runtime confidence would come from booting Book3E kernels, exercising page faults, decrementer/external interrupts, and CPU hotplug or secondary-thread bring-up paths.

