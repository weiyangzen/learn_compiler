# Research: sources/linux/arch/powerpc/kvm/book3s_pr.c

## Purpose
This file is the main Book3S PR-mode KVM backend for systems where the guest runs in problem state rather than hypervisor mode. It owns vCPU lifecycle, guest entry/exit policy, interrupt injection, page-fault handling, external facility ownership, register ioctls, MMU notifier hooks, and module registration for the PR implementation.

## Important APIs/Data Structures
- Core execution/lifecycle:
  - `kvmppc_vcpu_run_pr()`
  - `kvmppc_handle_exit_pr()`
  - `kvmppc_core_vcpu_create_pr()`
  - `kvmppc_core_vcpu_free_pr()`
  - `kvmppc_core_vcpu_load_pr()`
  - `kvmppc_core_vcpu_put_pr()`
- Guest state transfer:
  - `kvmppc_copy_to_svcpu()`
  - `kvmppc_copy_from_svcpu()`
  - `kvmppc_recalc_shadow_msr()`
- Interrupt/exception helpers:
  - `kvmppc_inject_interrupt_pr()`
  - `kvmppc_handle_pagefault()`
  - `kvmppc_exit_pr_progint()`
  - `kvmppc_handle_ext()`, `kvmppc_giveup_ext()`
  - `kvmppc_handle_fac()`, `kvmppc_giveup_fac()` on 64-bit
  - TM helpers `kvmppc_save_tm_pr()` / `restore_tm_pr()`
- Register/MMU/VM ops:
  - `kvm_arch_vcpu_ioctl_get_sregs_pr()`
  - `kvm_arch_vcpu_ioctl_set_sregs_pr()`
  - `kvmppc_get_one_reg_pr()`
  - `kvmppc_set_one_reg_pr()`
  - `kvm_ops_pr` dispatch table

## Control Flow
- Guest run path:
  - `kvmppc_vcpu_run_pr()` validates vCPU sanity, sets up debug state, prepares to enter, gives up host FP/VMX/VSX state, preloads guest FP if enabled, and calls `__kvmppc_vcpu_run()` in assembly.
  - The assembly path returns to `kvmppc_handle_exit_pr()`, which decodes the exit reason and either re-enters the guest or exits to userspace.
- Exit handling:
  - Storage/segment exits either map missing segments, resolve guest page faults, or inject guest storage/segment exceptions.
  - Program/emulation exits use `kvmppc_exit_pr_progint()` to emulate instructions, raise guest program interrupts, or turn accesses into MMIO/userspace exits.
  - Syscall exits multiplex guest syscalls, PAPR hypercalls, OSI hypercalls, and KVM PV hypercalls.
  - FP/Altivec/VSX unavailable exits either emulate paired-single code or lazily load the requested external provider.
  - Facility-unavailable, trace, machine-check, decrementer, and external interrupts are handled with guest reinjection or userspace exit as appropriate.
- MMU behavior:
  - `kvmppc_handle_pagefault()` translates guest addresses through the Book3S MMU backend, maps visible GPA pages into host shadow state, patches `dcbz` when necessary, or routes accesses to MMIO.
  - MMU notifier hooks flush HPTE cache entries on GFN invalidation and dirty-log retrieval.
- State ownership:
  - `kvmppc_handle_ext()` and `kvmppc_giveup_ext()` lazily transfer FP/Altivec/VSX ownership between host thread state and guest state.
  - Transactional-memory helpers preserve guest TM state and adjust shadow MSR semantics.
- Initialization:
  - `kvmppc_book3s_init_pr()` checks processor compatibility, installs `kvm_ops_pr`, and initializes the HPTE slab cache.

## Dependencies
- Tightly coupled to:
  - the assembly guest-entry/exit path in `book3s_interrupts.S` and `book3s_segment.S`
  - the PR MMU backend and HPTE cache code
  - PAPR hcall support in `book3s_pr_papr.c`
  - paired-single emulation in `book3s_paired_singles.c`
  - tracepoints from `trace_pr.h`
- Uses many PowerPC architecture facilities:
  - MSR/SPR manipulation
  - SLB/BAT/segment MMU state
  - TM, TAR, FSCR, VSX, Altivec
- Integrates deeply with common KVM core APIs for vCPU run, MMIO, dirty logging, SRCU, memslots, and guest debug.

## Integration Points
- Exposes the complete PR-mode backend through `struct kvmppc_ops kvm_ops_pr`.
- Cooperates with userspace through:
  - `KVM_EXIT_MMIO`
  - `KVM_EXIT_PAPR_HCALL`
  - `KVM_EXIT_OSI`
  - `KVM_EXIT_DEBUG`
  - register and sregs ioctls
- Bridges host thread state and guest architectural state via lazy ownership of FP/vector/facility resources.
- Relies on MMU helpers to map guest-visible GPAs and on hcall emulation layers to implement PAPR semantics.

## Risks
- This file is feature-dense and architecture-conditional; behavior differs materially across 32-bit vs 64-bit, SLB vs BAT, TM/no-TM, and CPU capability combinations.
- The `dcbz` workaround intentionally sacrifices guest NX semantics for affected guests by trapping and patching executable pages.
- Correctness depends on exact synchronization among shadow-vCPU state, guest-owned external providers, and shadow MSR/FSCR state; races here would be catastrophic but hard to localize.
- POWER9/radix compatibility is explicitly rejected, so deployment assumptions must match the HPT-only constraint.
- Exit handling defaults to `BUG()` on unknown interrupts, making unsupported hardware/feature interactions fail hard.

## Test/Build Signals
- Module init/exit (`kvmppc_book3s_init_pr()` / `kvmppc_book3s_exit_pr()`) and `MODULE_*` metadata provide clear build/load boundaries.
- Tracepoints (`trace_kvm_exit`, `trace_kvm_book3s_reenter`, MMU traces) are the main runtime observability hooks.
- Functional signals include successful guest entry, correct reinjection of guest exceptions, working page-fault/MMIO behavior, stable FP/vector/TM state across exits, and valid userspace exits for PAPR/OSI/debug paths.
