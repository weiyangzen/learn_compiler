# Research: sources/linux/arch/x86/kvm/vmx/posted_intr.c

## Purpose
Implements VMX posted-interrupt management for KVM vCPUs, including per-CPU wakeup lists, descriptor updates across schedule in/out, posted-interrupt wakeup handling, and irqfd/VT-d affinity programming.

## Important APIs/Data Structures
- `struct pi_desc`: hardware posted-interrupt descriptor manipulated through VMX/APICv helpers.
- Per-CPU `wakeup_vcpus_on_cpu` list and `wakeup_vcpus_on_cpu_lock`: track blocked vCPUs that should be awakened by a wakeup vector.
- `vmx_vcpu_pi_load()` / `vmx_vcpu_pi_put()`: main schedule-in / schedule-out hooks.
- `pi_wakeup_handler()`: interrupt handler for `POSTED_INTR_WAKEUP_VECTOR`.
- `vmx_pi_update_irte()`: programs VT-d posted-interrupt delivery for irqfd-backed interrupts.

## Control Flow
- `vmx_vcpu_pi_load()` updates `PID.NDST`, clears suppress-notification, restores the normal posted-interrupt vector, removes migrated vCPUs from the prior CPU’s wakeup list, and sets `ON` if PIR bits are pending.
- `vmx_vcpu_pi_put()` decides whether the vCPU needs wakeup-vector handling; blocked, interruptible vCPUs are enqueued through `pi_enable_wakeup_handler()`, otherwise notifications are suppressed.
- `pi_wakeup_handler()` scans the current CPU’s wakeup list and wakes tasks whose descriptors have `ON` set.
- `pi_apicv_pre_state_restore()` clears posted-interrupt pending state before restoring APICv-related state.
- `vmx_pi_start_bypass()` forces `KVM_REQ_UNBLOCK` on all vCPUs when bypass IRQ support becomes relevant after a VM already has blocked vCPUs.

## Dependencies
- APICv/posted interrupt primitives from `asm/posted_intr.h`.
- KVM IRQ bypass / irqfd infrastructure from `linux/kvm_irqfd.h` and `irq_set_vcpu_affinity()`.
- VMX/TDX predicates from `vmx.h` and `tdx.h`.

## Integration Points
- Called from VMX vCPU load/put paths and from TDX load/put paths, since TDX reuses posted interrupts.
- Cooperates with VT-d posted interrupts through IRTE programming in `vmx_pi_update_irte()`.
- Uses `kvm_make_all_cpus_request()` to synchronize unblock behavior when IRQ bypass state changes.

## Risks
- This code is lock-order sensitive: IRQ disabling, per-CPU locks, and migration races are explicitly handled. Any regression here can deadlock scheduler/wakeup paths.
- Descriptor control writes must remain atomic; stale snapshots would corrupt `PID.ON`, `NV`, or destination APIC state.
- TDX support is intentionally limited in wakeup decisions; mixing normal VMX and TDX assumptions incorrectly would break blocked TD wakeups.

## Test/Build Signals
- Build signal is tight coupling to APICv/posted-interrupt feature macros and irq remapping APIs.
- Runtime signals include `WARN_ON_ONCE()` when bypass is started without capability and `WARN()` if `SN` is unexpectedly set before blocking.
- Effective validation usually comes from APICv, irqfd, VT-d posted interrupt, and CPU hotplug coverage rather than unit tests.
