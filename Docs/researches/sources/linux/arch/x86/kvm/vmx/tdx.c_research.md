# Research: sources/linux/arch/x86/kvm/vmx/tdx.c

## Purpose
Implements KVM’s Intel TDX backend for VMX: TDX hardware setup, TD and TD-vCPU lifecycle management, SEAMCALL orchestration, secure EPT population/zap, TD entry/exit handling, TDVMCALL/MMIO/MSR emulation, capability ioctls, and teardown/HKID reclamation.

## Important APIs/Data Structures
- `struct kvm_tdx` and `struct vcpu_tdx`: per-VM and per-vCPU protected-state containers declared in `tdx.h`.
- Lifecycle entry points: `tdx_hardware_setup()`, `tdx_vm_init()`, `tdx_vm_ioctl()`, `tdx_vcpu_create()`, `tdx_vcpu_unlocked_ioctl()`, `tdx_vcpu_free()`, `tdx_vm_destroy()`.
- Guest entry/exit core: `tdx_vcpu_run()`, `tdx_vcpu_enter_exit()`, `tdx_handle_exit()`, `tdx_get_exit_info()`.
- Secure EPT hooks: `tdx_sept_set_private_spte()`, `tdx_sept_link_private_spt()`, `tdx_sept_remove_private_spte()`, `tdx_track()`.
- TDVMCALL and emulation helpers: `handle_tdvmcall()`, `tdx_emulate_io()`, `tdx_emulate_mmio()`, `tdx_emulate_cpuid()`, `tdx_complete_emulated_msr()`.
- HKID/control-page management: `tdx_mmu_release_hkid()`, `tdx_reclaim_td_control_pages()`, `tdx_flush_vp_on_cpu()`.

## Control Flow
- Hardware enablement starts in `tdx_hardware_setup()`: it checks VMX/EPT/APICv/OSXSAVE/platform prerequisites, queries module sysinfo in `__tdx_hardware_setup()`, sizes `vt_x86_ops`, and installs secure-EPT callbacks.
- VM creation uses `tdx_vm_init()` to mark the VM as protected/private-memory capable, while `KVM_TDX_INIT_VM` flows through `tdx_td_init()` and `__tdx_td_init()` to allocate a guest HKID, TDR/TDCS pages, create the TD with `TDH.MNG.*` SEAMCALLs, and cache TD attributes/XFAM/TSC state.
- vCPU creation is split: `tdx_vcpu_create()` initializes KVM-side invariants, while `KVM_TDX_INIT_VCPU` triggers `tdx_vcpu_init()` / `tdx_td_vcpu_init()` to allocate TDVPR/TDCX pages, create/init the TDX VP, and enable posted interrupts in the TD VMCS.
- Guest entry runs through `tdx_vcpu_run()`, which handles posted interrupts, invokes `tdh_vp_enter()` via `tdx_vcpu_enter_exit()`, restores host XSAVE/debug state, and classifies fastpath exits.
- Exit handling in `tdx_handle_exit()` converts TDX/TDCALL/TDVMCALL exits into KVM-visible exceptions, MMIO, PIO, hypercalls, MSR emulation, EPT violation handling, or fatal/system-event exits.
- Private memory population flows through secure-EPT callbacks and `tdx_vcpu_init_mem_region()`: before finalization it uses `TDH.MEM.PAGE.ADD`, afterward it uses `TDH.MEM.PAGE.AUG`. Zap/remove paths block ranges, bump TD epoch with `tdx_track()`, remove pages, and flush by HKID.
- Teardown disassociates VPs, flushes them on owning CPUs, completes `TDH.MNG.VPFLUSHDONE`, flushes per-package caches, frees HKIDs, and finally reclaims TDR/TDCS/TDVPR/TDCX pages.

## Dependencies
- TDX SEAMCALL ABI from `<asm/tdx.h>` plus local field/error definitions in `tdx_arch.h` and `tdx_errno.h`.
- VMX core, APICv, MMU, guest_memfd, and posted-interrupt infrastructure from `vmx.h`, `mmu.h`, `posted_intr.h`, `irq.h`, and generic KVM x86 code.
- CPU hotplug, misc cgroup charging, XSAVE/XCR/XSS management, and tracepoints.

## Integration Points
- Extends `vt_x86_ops` with secure-EPT hooks and protected-interrupt callbacks during hardware setup.
- Reuses posted interrupt code for TD wakeup and interrupt delivery.
- Exposes VM- and vCPU-scoped ioctls (`KVM_TDX_*`) to userspace for capabilities, VM init/finalize, vCPU init, memory measurement/population, and CPUID retrieval.
- Bridges TDX exits into the generic KVM device model via `KVM_EXIT_HYPERCALL`, `KVM_EXIT_TDX`, MMIO exits, and common MSR/PIO emulation helpers.

## Risks
- This file is concurrency-heavy and security-critical: SEAMCALL retries, `mmu_lock` ordering, CPU migration, and package-level cache flush sequencing are all correctness-sensitive.
- Protected-memory operations depend on precise synchronization between KVM mirror page tables and the TDX module’s SEPT/epoch model; mistakes can corrupt private mappings or deadlock on `TDX_OPERAND_BUSY`.
- Many error paths deliberately leak pages or disable TDX rather than attempting unsafe recovery; operational failures can therefore strand resources.
- Guest ABI shaping is spread across CPUID filtering, TD params construction, emulated MSRs, and TDVMCALL contracts, so version skew with userspace or older TDX modules is a real compatibility risk.

## Test/Build Signals
- Build signals include `CONFIG_KVM_INTEL_TDX`, `KVM_SANITY_CHECK_VM_STRUCT_SIZE(kvm_tdx)`, and the final `vt_x86_ops` hook installation.
- Runtime signals are extensive: `TDX_BUG_ON*()` wrappers mark VMs bugged and ratelimit SEAMCALL failures, while capability/setup checks print explicit prerequisite failures.
- There are no file-local tests; validation depends on TDX-enabled KVM selftests, userspace ioctl coverage, and successful guest bring-up/teardown on TDX-capable hardware.
