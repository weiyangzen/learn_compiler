# Research: sources/linux/arch/arm64/kernel/mte.c

## Purpose
Implements arm64 Memory Tagging Extension support across kernel enablement, per-task userspace mode control, page-tag synchronization, ptrace tag copying, suspend handling, and preferred per-CPU fault mode policy.

## Important APIs/Data Structures
Key entry points include `mte_sync_tags()`, `memcmp_pages()`, `mte_enable_kernel_*()`, `mte_thread_init_user()`, `mte_thread_switch()`, `mte_cpu_setup()`, `mte_suspend_enter()/exit()`, `set_mte_ctrl()`, `get_mte_ctrl()`, `mte_ptrace_copy_tags()`, and `mte_probe_user_range()`. Important state includes per-CPU `mte_tcf_preferred` and the static key `mte_async_or_asymm_mode` when KASAN HW tags are enabled.

## Control Flow
The file first handles page/tag lifecycle: it clears and marks tags when PTEs are installed and prevents KSM from merging tagged pages. Kernel enablement programs `SCTLR_EL1`, `MAIR_EL1`, `GCR_EL1`, `RGSR_EL1`, and clears tag-fault registers depending on sync/async/asymm/store-only policy. Per-task control flows through `set_mte_ctrl()`, which encodes prctl bits into thread state and updates live registers for `current`. Context switch recomputes the user-visible `SCTLR_EL1` mode, updates GCR exclusions, disables TCO on entry, and checks for deferred async EL1 faults. Ptrace support walks another task’s pages, validates `VM_MTE`, and copies allocation tags granule-by-granule to or from a tracer buffer.

## Dependencies
Depends on MTE sysreg definitions, generic mm/page/folio code, hugetlb support, KASAN HW tags integration, ptrace credential checks, CPU capability tests, and uaccess/iovec helpers.

## Integration Points
This file spans MM, scheduler, ptrace, suspend/resume, sysfs, and user ABI paths. It is the architecture center for both kernel-internal MTE mode and userspace-exposed tag-checking policy.

## Risks
MTE is stateful across pages, tasks, and CPUs, so ordering bugs are serious: tags must be visible before mappings go live, async fault state must not be lost on switch/suspend, and ptrace access must not expose untagged or non-`VM_MTE` pages incorrectly. The user ABI combines system preference and per-task request bits, which is easy to misunderstand.

## Test/Build Signals
Signals include one-time info logs when kernel MTE modes are enabled, sysfs files `mte_tcf_preferred` per CPU, warnings for unexpected tagged-page invariants, and build-feature gating through `CONFIG_KASAN_HW_TAGS` and architecture capability checks.
