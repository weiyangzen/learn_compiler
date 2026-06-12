# Research: sources/linux/arch/powerpc/kvm/book3s_hv_builtin.c

## Purpose

`book3s_hv_builtin.c` contains HV-mode helper code that must be available in the built-in kernel image rather than only in the module-backed main HV implementation. It handles early CMA reservation for guest hash page tables, real-mode hypercall helpers, HV-mode activity tracking, random-number support, low-level interrupt/IPI delivery, guest interrupt injection helpers, and deferred guest TLB flushing.

## Important APIs And Data Structures

- HPT/CMA support:
  - `kvm_alloc_hpt_cma()`
  - `kvm_free_hpt_cma()`
  - `kvm_cma_reserve()`
  - static global `kvm_cma` and `kvm_cma_resv_ratio`
- HV activity accounting:
  - `kvm_hv_vm_activated()`
  - `kvm_hv_vm_deactivated()`
  - `kvm_hv_mode_active()`
  - static `atomic_t hv_vm_count`
- Real-mode helpers and hypercall support:
  - `kvmppc_rm_h_confer()`
  - `kvmppc_hcall_impl_hv_realmode()`
  - `kvmppc_rm_h_random()`
- Interrupt and IPI support:
  - `kvmhv_rm_send_ipi()`
  - `kvmhv_commence_exit()`
  - `kvmppc_inject_interrupt_hv()`
  - `kvmppc_guest_entry_inject_int()`
- Guest state update helpers:
  - `kvmppc_set_msr_hv()`
  - `kvmppc_check_need_tlb_flush()`

## Control Flow

- Early boot can parse `kvm_cma_resv_ratio` from the kernel command line with `early_parse_kvm_cma_resv()`.
- `kvm_cma_reserve()` runs during early initialization, and only on HV-capable CPUs. It calculates a percentage-based reservation from physical memory and declares a contiguous CMA region aligned for hash page tables.
- `kvm_alloc_hpt_cma()` and `kvm_free_hpt_cma()` are thin wrappers over CMA allocation/release with alignment and chunk-size expectations suitable for HPT backing storage.
- `kvmppc_rm_h_confer()` runs in real mode and uses vcore bitmaps (`conferring_threads`, `napping_threads`, entry map) to decide whether the caller should yield or just continue guest execution.
- `kvm_hv_vm_activated()` and `kvm_hv_vm_deactivated()` update `hv_vm_count` under `cpus_read_lock()` to serialize with CPU online operations that HV KVM needs to block.
- `kvmppc_hcall_impl_hv_realmode()` checks whether a hypercall number maps to a real-mode handler table entry.
- `kvmhv_rm_send_ipi()` chooses the platform-specific wakeup mechanism: `msgsnd` on newer CPUs, same-core `msgsnd` on POWER8, or XICS/OPAL MFRR pokes otherwise.
- `kvmhv_commence_exit()` is called from assembly exit handlers and sets per-thread exit bits, coordinates split-mode state, and interrupts sibling threads in the vcore so they also leave the guest.
- `kvmppc_set_msr_hv()` updates the guest MSR shadow and handles TM-associated host-side bookkeeping before export to the rest of the HV backend.
- `inject_interrupt()` and its public wrapper `kvmppc_inject_interrupt_hv()` synthesize guest interrupt delivery by saving SRR0/SRR1, applying LPCR[AIL] rules, shifting TM state if needed, setting guest PC, and clearing cede state.
- `kvmppc_guest_entry_inject_int()` is the pre-entry fast path for external/decrementer interrupts and doorbell state on non-POWER9 paths.
- `kvmppc_check_need_tlb_flush()` performs per-CPU guest TLB invalidation when the VM’s `need_tlb_flush` cpumask indicates that this CPU still carries stale translations.

## Dependencies

- Linux facilities for CPU hotplug, CMA, memblock, atomics, scheduling, and initialization.
- PowerPC architecture and platform support: XICS/XIVE, OPAL, decrementer and timebase, doorbells, HMI/TM state, PACA-local KVM state.
- Internal Book3S headers `book3s_xics.h`, `book3s_xive.h`, and `book3s_hv.h`.
- An external real-mode hypercall dispatch table: `hcall_real_table[]`.

## Integration Points

- Serves the main HV backend in `book3s_hv.c` through exported symbols such as HPT CMA allocators, HV activity tracking, interrupt injection, real-mode hypercall capability checks, and TLB flush helpers.
- Bridges assembly real-mode exit/interrupt handlers to C code via `kvmhv_commence_exit()`.
- Ties early boot memory reservation to later guest HPT allocation behavior.
- Couples guest entry/exit with platform interrupt controllers and OPAL services.

## Risks

- Early CMA sizing is percentage-based and global; incorrect sizing can waste memory or starve large-HPT guests.
- The code mixes real-mode assumptions, host CPU feature checks, and platform interrupt-controller differences, which raises portability and maintenance risk across POWER generations.
- `hv_vm_count` is used as a system-level interlock for CPU onlining behavior; refcount imbalance would have host-wide effects beyond one VM.
- Guest interrupt injection must preserve architectural edge cases such as TM suspension and LPCR[AIL] remapping.
- TLB flush correctness depends on `need_tlb_flush` bit maintenance elsewhere; clearing the bit after flush is intentionally ordered and stateful.

## Test/Build Signals

- `early_param("kvm_cma_resv_ratio", ...)` is a build/runtime signal that boot-argument coverage matters for this file.
- Several helpers are `EXPORT_SYMBOL_GPL`, indicating cross-object linkage expectations and making successful kernel link/module integration an important validation point.
- `WARN_ON_ONCE` in `kvmhv_rm_send_ipi()` and other paths acts as a runtime signal for impossible topology/controller combinations.
- The code is sensitive to `CPU_FTR_HVMODE`, `CPU_FTR_ARCH_300`, `CPU_FTR_ARCH_207S`, and interrupt-controller configuration, so build and runtime coverage needs multiple platform variants.
