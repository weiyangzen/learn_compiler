# Research: sources/linux/arch/arm64/kvm/arm.c

## Purpose
This file is the central arm64 KVM architecture implementation. It owns VM and vCPU lifecycle hooks, capability/ioctl exposure, the main vCPU run loop, interrupt injection plumbing, and host EL2/hypervisor bootstrap for VHE, nVHE, nested virtualization, and protected KVM modes. It is effectively the integration hub that wires timers, VGIC, PMU, sysregs, nested state, and hypervisor memory mappings into the generic KVM core.

## Important APIs/data structures
- `enum kvm_mode` and the file-local `kvm_mode` select default, protected, nested, or disabled operation, with early boot parsing through `early_param()`.
- `enum kvm_wfx_trap_policy` plus `kvm_wfi_trap_policy` / `kvm_wfe_trap_policy` control whether guest WFI/WFE are trapped or allowed to block naturally.
- `struct kvm_ioctl_cap_map` and `kvm_get_cap_for_kvm_ioctl()` map VM ioctls to advertised `KVM_CAP_*` requirements.
- VM lifecycle entrypoints: `kvm_arch_alloc_vm()`, `kvm_arch_init_vm()`, `kvm_arch_destroy_vm()`, `kvm_arch_vm_ioctl()`, `kvm_vm_ioctl_enable_cap()`, and `kvm_vm_ioctl_check_extension()`.
- vCPU lifecycle entrypoints: `kvm_arch_vcpu_precreate()`, `kvm_arch_vcpu_create()`, `kvm_arch_vcpu_destroy()`, `kvm_arch_vcpu_load()`, `kvm_arch_vcpu_put()`, `kvm_arch_vcpu_ioctl()`, `kvm_arch_vcpu_ioctl_run()`.
- Power/scheduling state lives in `vcpu->arch.mp_state` guarded by `vcpu->arch.mp_state_lock`; helpers like `kvm_arm_vcpu_power_off()`, `kvm_arm_vcpu_suspend()`, and `kvm_arch_vcpu_runnable()` use it.
- `struct kvm_mpidr_data` is populated by `kvm_init_mpidr_data()` to accelerate MPIDR-to-vCPU lookup; it is published with RCU and consumed by `kvm_mpidr_to_vcpu()`.
- EL2 bootstrap state is held in per-CPU `kvm_init_params`, `kvm_hyp_vector`, `kvm_arm_hyp_stack_base`, and `kvm_hyp_initialized`.

## Control flow
- VM creation starts in `kvm_arch_init_vm()`: validate VM type, initialize locks and nested state, share the `struct kvm` with hyp, allocate `supported_cpus`, initialize stage-2 MMU, optionally reserve/provision pKVM state, then early-init VGIC, timers, hypercalls, and max-vCPU limits.
- vCPU creation in `kvm_arch_vcpu_create()` initializes timer/PMU/pvtime state, binds the vCPU to the VM stage-2 MMU, invalidates any cached MPIDR compression map, initializes VGIC state, and shares the vCPU object with hyp.
- The first runnable transition is gated by `kvm_arch_vcpu_run_pid_change()`: finalize sysregs, map VGIC hardware resources, prepare nested VNCR/GIC state, calculate trap policies, enable timers and PMU, finalize GICv5 PPI state, and create hyp-side VM/vCPU objects for pKVM before setting `HAS_RAN_ONCE`.
- `kvm_arch_vcpu_ioctl_run()` is the main execution loop. It completes pending MMIO returns, loads the vCPU, processes signal masks, repeatedly services KVM requests, flushes nested/GIC/PMU state, marks `IN_GUEST_MODE`, enters EL2 through `kvm_arm_vcpu_enter_exit()`, syncs timer/GIC/PMU/FP state on exit, handles early trap classes, detects forbidden AArch32 drops, and dispatches final exit handling back to userspace.
- Request handling is centralized in `check_vcpu_requests()`: VM death, sleep, reset, async VGIC updates, steal-time recording, GICv4 reload, PMU reload/resync, suspend wakeup delivery, dirty-ring exits, and nested requests are processed before guest re-entry.
- vCPU load/put paths are heavily ordered. `kvm_arch_vcpu_load()` updates VMIDs, may flush per-CPU context when a different vCPU from the same VM previously ran, then loads timer, VGIC, debug, FGT, VHE state, FP, PMU, pvtime, WFI/WFE trap bits, pointer-auth traps, and pKVM hyp context. `kvm_arch_vcpu_put()` reverses that order and clears active VMID state.
- Host EL2 bring-up is split across `init_hyp_mode()`, `kvm_init_vector_slots()`, `init_subsystems()`, and `kvm_arm_init()`. This allocates hyp page tables/stacks/per-CPU regions, maps hyp text/data/rodata/BSS, prepares CPU init params, seeds sanitized ID register snapshots, optionally initializes protected KVM memory protection, then initializes timers, VGIC, tracing, VMID allocator, and generic KVM core registration.

## Dependencies
- Generic KVM core types and request machinery from `linux/kvm_host.h` and related KVM headers.
- Arm64-specific helpers from `asm/kvm_*`, `asm/sysreg`, `asm/tlbflush`, `asm/cacheflush`, and `asm/cpufeature`.
- Device subsystems integrated here include VGIC (`kvm/arm_vgic.h`), timers, PMU, PSCI, SMCCC hypercalls, pvtime, pointer authentication, nested virtualization, and protected KVM (`asm/kvm_pkvm.h`).
- Initialization depends on CPU capability finalization, EL2 availability, sanitized feature registers, PSCI firmware services for pKVM, and optional SVE/MTE/ptrauth/FGT/NV hardware features.

## Integration points
- User-visible VM ioctls are surfaced through `kvm_arch_vm_ioctl()` and capability checks via `kvm_vm_ioctl_check_extension()` / `kvm_vm_ioctl_enable_cap()`.
- User-visible vCPU configuration goes through `KVM_ARM_VCPU_INIT`, register get/set ioctls, events ioctls, and `KVM_ARM_VCPU_FINALIZE` in `kvm_arch_vcpu_ioctl()`.
- `kvm_arch_create_vm_debugfs()` exposes sysreg and stage-2 page-table debug views.
- IRQ routing and bypass hook into irqfd/irqbypass via `kvm_arch_irq_bypass_add_producer()`, `...del_producer()`, `...stop()`, and `...start()`.
- Runtime trap policy depends on `kvm_vcpu_load_debug()` from `debug.c` and `kvm_vcpu_load_fgt()` from `config.c`, making this file the execution-time consumer of those subsystems.
- `module_init(kvm_arm_init)` ties the whole architecture backend into kernel boot/module initialization.

## Risks
- Ordering is critical throughout guest entry/exit. The file documents strict sequencing between timer, VGIC, PMU, FP, nested state, and guest-mode bookkeeping; reordering can cause lost interrupts, stale timer state, or corrupted PMU/debug state.
- pKVM and nVHE initialization has many partial-failure paths. Missed teardown after hyp sharing, stack/per-CPU allocation, or protected-mode reservation would leak memory or leave hyp state inconsistent.
- `kvm_init_mpidr_data()` trades correctness for a compressed lookup cache published with RCU. Any future changes to vCPU topology or MPIDR semantics must preserve invalidation via `kvm_destroy_mpidr_data()`.
- WFI/WFE trap policy is performance-sensitive and tied to VGIC model-specific assumptions such as GICv5 behavior and vLPI counts.
- Nested virtualization, AArch32 EL0 constraints, and pointer-auth handling all branch on subtle feature combinations; unsupported mixes are rejected, but regressions here can present invalid guest-visible CPU models.

## Test/build signals
- Build-time signals include heavy use of `CONFIG_LOCKDEP`, `CONFIG_CPU_PM`, `CONFIG_GUEST_PERF_EVENTS`, and architecture feature macros such as `ARM64_HAS_NESTED_VIRT`, `ARM64_KVM_HVHE`, and `ARM64_HAS_STAGE2_FWB`.
- Runtime warnings/errors are emitted through `WARN_ON`, `WARN_ON_ONCE`, `KVM_BUG_ON`, and `kvm_err()` for invalid feature combinations, hyp init failures, and protected-mode prerequisites.
- Tracepoints `trace_kvm_entry`, `trace_kvm_exit`, and `trace_kvm_irq_line` provide run-loop and interrupt observability.
- Successful initialization is signaled by the `kvm_info()` mode banner in `kvm_arm_init()`, while failures unwind through `out_subs`, `out_hyp`, and `out_err` labels with explicit logging.
