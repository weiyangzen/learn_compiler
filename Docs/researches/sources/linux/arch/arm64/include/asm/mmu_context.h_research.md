# Research: sources/linux/arch/arm64/include/asm/mmu_context.h

## Purpose
Implements the arm64 process-address-space context-switch contract: TTBR0 reservation, idmap installation/removal, TCR.T0SZ updates, ASID switching, saved TTBR0 management, and per-task CPU-mask constraints.

## Important APIs/Data Structures
Important interfaces are `contextidr_thread_switch()`, `cpu_set_reserved_ttbr0()`, `cpu_switch_mm()`, `cpu_uninstall_idmap()`, `cpu_install_idmap()`, `cpu_install_ttbr0()`, `cpu_enable_swapper_cnp()`, `check_and_switch_context()`, `init_new_context()`, `update_saved_ttbr0()`, `enter_lazy_tlb()`, `switch_mm()`, `task_cpu_possible_mask()`, `arm64_mm_context_get/put()`, `mm_untag_mask()`, and `arch_vma_access_permitted()`.

## Control Flow
The file’s control flow follows the lifetime of an MM context. New contexts start with ASID 0 and pkey 0 reserved. Context switches either install a reserved TTBR0 for `init_mm` or call `check_and_switch_context()` for user address spaces, then refresh the task’s saved TTBR0 for SW-TTBR0 PAN. Separate helpers temporarily swap in the idmap around suspend, kexec, and resume transitions while flushing TLBs and adjusting `TCR_EL1.T0SZ`. It also gates compat tasks to CPUs that support 32-bit EL0 when necessary.

## Dependencies
Depends on TLB/cache/sysreg helpers, pkeys, GCS, CPU hotplug masks, PAN implementation choices, and low-level TTBR replacement code.

## Integration Points
This header sits on the core scheduler/MM boundary for arm64. Context-switch code, suspend/resume, KPTI/PAN, pkeys, and compat-task placement all consume its helpers.

## Risks
MMU context code is extremely fragile. Incorrect TTBR0/T0SZ sequencing can create transient aliasing or stale translations, especially around idmap transitions. Saved-TTBR0 handling is also subtle because it interacts with PAN, ASID rollover, and lazy TLB behavior.

## Test/Build Signals
Signals include stable context switching under heavy process churn, successful suspend/hibernate/kexec transitions, correct SW-PAN behavior, and proper restriction of compat tasks on heterogeneous systems.
