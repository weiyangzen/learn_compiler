# Research: sources/linux/arch/arm64/kvm/arch_timer.c

## Purpose
- Implements KVM’s arm64 architected timer virtualization, including direct hardware timer use, emulated timers, guest IRQ injection, nested virtualization handling, and timer configuration UAPI.

## Important APIs/Data Structures
- `struct arch_timer_context` models one guest timer state; `struct arch_timer_cpu` aggregates per-vCPU timers and hrtimers.
- `get_timer_map` decides which timers are direct vs emulated based on VHE/nVHE and nested virtualization state.
- Core runtime APIs include `kvm_timer_vcpu_load`, `kvm_timer_vcpu_put`, `kvm_timer_vcpu_reset`, `kvm_timer_enable`, `kvm_timer_update_run`, `kvm_arm_timer_{read,write}_sysreg`, and `kvm_vm_ioctl_set_counter_offset`.
- IRQ integration uses `host_vtimer_irq`, `host_ptimer_irq`, `kvm_arch_timer_handler`, `timer_chip`, and a dedicated IRQ domain when needed.
- Static keys `has_gic_active_state` and `broken_cntvoff_key` gate fast-path behavior and erratum workarounds.

## Control Flow
- Hypervisor init `kvm_timer_hyp_init` obtains timer hardware info, initializes host IRQ routing, requests per-CPU timer IRQs, configures vCPU affinity, and enables erratum handling.
- Per-vCPU init sets up timer contexts, default offsets, and background/emulation hrtimers.
- On vCPU entry, `kvm_timer_vcpu_load` maps current direct/emulated roles, restores direct timer state into hardware, updates injected IRQ state, optionally emulates non-direct timers, and programs trap policy.
- On vCPU exit, `kvm_timer_vcpu_put` saves direct timer state, cancels emulation timers, optionally arms a background timer while the vCPU blocks, and clears active IRQ state for GICv5.
- Reads/writes of timer sysregs either operate on saved software state for emulated timers or save/restore hardware state around accesses for direct timers.
- Timer expiration is driven either by physical timer IRQs (`kvm_arch_timer_handler`) or by hrtimer callbacks for emulated/background timers, each recomputing whether the guest-visible timer should actually fire.

## Dependencies
- Depends on arm architected timer infrastructure, KVM vCPU sysreg state, VGIC mapping/injection APIs, IRQ domain/chip infrastructure, nested virtualization helpers, and hrtimer/timecounter code.

## Integration Points
- This is the main bridge between guest-visible CNTV/CNTP/CNTH* state and host timer hardware.
- Integrates tightly with VGIC for IRQ routing, with nested virtualization policy for EL1/EL2 timer exposure, and with KVM userspace through timer IRQ attributes and VM counter-offset ioctls.
- Uses generic KVM run-structure sync bits when the guest uses a userspace irqchip instead of an in-kernel VGIC.

## Risks
- The file mixes multiple execution models: direct timers, emulated timers, VHE/nVHE, userspace vs in-kernel irqchip, and nested virtualization. State mismatches across those modes are the primary complexity risk.
- CNTVOFF/CNTPOFF errata handling is subtle; some hardware requires trapping paths that are both slower and easy to misconfigure.
- IRQ active-state handling differs across GIC versions, especially GICv5, and mistakes can produce lockups or interrupt storms.
- Timer offsets are virtualization-correctness critical; a bad offset corrupts guest timekeeping globally.

## Test/Build Signals
- Tracepoints such as `trace_kvm_get_timer_map`, `trace_kvm_timer_update_irq`, `trace_kvm_timer_emulate`, `trace_kvm_timer_save_state`, and `trace_kvm_timer_restore_state` provide strong runtime observability.
- The file exposes explicit initialization, CPU-up/down, vCPU init/load/put/reset/terminate, and ioctl entry points, giving many targeted probe points for testing.
- Heavy feature branching across VHE, nested virtualization, GIC versions, pKVM, and errata means high-value testing requires a broad hardware/config matrix.
