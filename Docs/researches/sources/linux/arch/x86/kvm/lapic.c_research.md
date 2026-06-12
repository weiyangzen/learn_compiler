# Research: sources/linux/arch/x86/kvm/lapic.c

## Purpose

`lapic.c` is KVM x86's in-kernel implementation of the guest local APIC. It virtualizes LAPIC register state, interrupt acceptance and prioritization, IPI routing, timer delivery, APIC state migration, xAPIC/x2APIC mode changes, and para-virtual interfaces such as PV EOI and vAPIC synchronization. The file is the concrete execution engine behind the declarations exposed in `lapic.h`.

## Important APIs/Data Structures

- `struct kvm_lapic` is the central state container. This file drives its MMIO device wrapper, register backing page, software/hardware enable tracking, interrupt state caches (`irr_pending`, `isr_count`, `highest_isr_cache`), timer state, pending INIT/SIPI events, and vAPIC/PV EOI metadata.
- `struct kvm_timer` is used as the LAPIC timer backend. The implementation maintains `period`, `target_expiration`, `tscdeadline`, `expired_tscdeadline`, `timer_advance_ns`, `pending`, and `hv_timer_in_use` to coordinate hrtimer and hardware-assisted timer delivery.
- APIC map support is implemented around `struct kvm_apic_map`, with `kvm_recalculate_phys_map()`, `kvm_recalculate_logical_map()`, and `kvm_recalculate_apic_map()` building fast-path destination lookup tables and inhibiting APICv when aliasing or mismatched IDs make the optimized map unsafe.
- Interrupt-facing entry points include `kvm_apic_set_irq()`, `kvm_irq_delivery_to_apic_fast()`, `__kvm_irq_delivery_to_apic()`, `kvm_apic_has_interrupt()`, `kvm_apic_ack_interrupt()`, `kvm_apic_set_eoi()`, and `kvm_apic_send_ipi()`.
- Timer-facing entry points include `kvm_wait_lapic_expire()`, `kvm_lapic_switch_to_hv_timer()`, `kvm_lapic_switch_to_sw_timer()`, `kvm_lapic_restart_hv_timer()`, `kvm_lapic_expired_hv_timer()`, `kvm_get_lapic_tscdeadline_msr()`, and `kvm_set_lapic_tscdeadline_msr()`.
- State-management entry points include `kvm_create_lapic()`, `kvm_free_lapic()`, `kvm_lapic_reset()`, `kvm_apic_get_state()`, `kvm_apic_set_state()`, `kvm_apic_set_base()`, `kvm_x2apic_msr_read()`, `kvm_x2apic_msr_write()`, `kvm_hv_vapic_msr_read()`, `kvm_hv_vapic_msr_write()`, `kvm_lapic_sync_from_vapic()`, and `kvm_lapic_sync_to_vapic()`.
- Important local helpers include IRR/ISR manipulation (`__kvm_apic_update_irr()`, `apic_clear_irr()`, `apic_set_isr()`, `apic_clear_isr()`), PPR/TPR handling (`__apic_update_ppr()`, `apic_set_tpr()`), and register access helpers (`kvm_lapic_get_reg()`, `kvm_lapic_set_reg()`, `kvm_lapic_reg_read()`, `kvm_lapic_reg_write()`).

## Control Flow

### APIC map maintenance and destination resolution

- Register writes that change software enablement, APIC IDs, LDR, DFR, or x2APIC mode mark `kvm->arch.apic_map_dirty` as `DIRTY`.
- `kvm_recalculate_apic_map()` consumes that dirty state under `apic_map_lock`, rebuilds physical and logical destination maps, publishes the new map with RCU, and updates APICv inhibit reasons when IDs alias, logical modes conflict, or xAPIC IDs diverge from KVM's fixed x2APIC/vCPU identity model.
- Interrupt routing first tries the optimized map in `__kvm_irq_delivery_to_apic_fast()`. If that is not usable, `__kvm_irq_delivery_to_apic()` falls back to scanning all vCPUs and using `kvm_apic_match_dest()`.

### Interrupt injection, acknowledgement, and EOI

- `kvm_apic_set_irq()` funnels requests into `__apic_accept_irq()`.
- `__apic_accept_irq()` switches on APIC delivery mode:
  - fixed/lowest-priority delivery updates TMR and calls the architecture hook `deliver_interrupt`;
  - remote read wakes the vCPU;
  - SMI/NMI use dedicated KVM injectors and kick the vCPU;
  - INIT/SIPI set LAPIC pending event bits and request event handling.
- `kvm_apic_has_interrupt()` computes PPR and asks `apic_has_interrupt_for_ppr()` whether a pending vector outranks the current processor priority.
- `kvm_apic_ack_interrupt()` clears IRR for the accepted vector, then either updates PPR directly for auto-EOI Hyper-V SynIC vectors or moves the vector into ISR and refreshes PPR.
- Guest EOIs flow through `apic_set_eoi()`, which pops the highest ISR vector, updates PPR, notifies Hyper-V SynIC if relevant, propagates EOIs to the I/O APIC path, and requests another event injection pass.

### LAPIC timer lifecycle

- Timer register programming flows through `kvm_lapic_reg_write()`:
  - `APIC_LVTT` updates timer mode and may cancel incompatible timer state;
  - `APIC_TMICT` cancels any running timer and starts a new one;
  - `APIC_TDCR` recomputes the divide count and retargets an active timer.
- Timer startup converges on `__start_apic_timer()` and `restart_apic_timer()`, which prefer a hardware-assisted deadline via `start_hv_timer()` when allowed and otherwise use hrtimer-backed software paths (`start_sw_period()` or `start_sw_tscdeadline()`).
- When a timer expires, `apic_timer_expired()` either injects immediately on APICv/posting paths or increments `pending`, requests unblock/event handling, and optionally kicks the vCPU.
- Periodic timers use `advance_periodic_target_expiration()` to move both kernel-time and TSC-based deadlines forward in lockstep and intentionally avoid catch-up storms if userspace paused the VM.
- `kvm_wait_lapic_expire()` is a latency compensation path for deadline timers. It busy-waits for the remainder of a deadline when KVM intentionally armed the host timer early, and adaptively tunes `timer_advance_ns` based on observed early/late delivery.

### Reset, migration, and APIC mode transitions

- `kvm_create_lapic()` allocates the LAPIC object, allocates or requests a backing register page, initializes the hrtimer, sets the initial APIC base bookkeeping, and wires the object as a `kvm_io_device`.
- `kvm_lapic_reset()` rebuilds architectural reset state: APIC base, APIC ID/version, LVT masks, DFR/LDR/ICR/TDCR/TMICT/IRR/ISR/TMR state, PPR, timer state, APICv bookkeeping, and arbitration priority.
- `kvm_apic_set_base()` validates legal xAPIC/x2APIC mode transitions, updates APIC base bits, refreshes APICv mode, and then recalculates APIC maps.
- `kvm_apic_get_state()` and `kvm_apic_set_state()` serialize/restore the register image, with `kvm_apic_state_fixup()` normalizing x2APIC-only invariants such as fixed IDs/LDRs and split-vs-unsplit ICR representation.
- `kvm_apic_accept_events()` consumes latched INIT/SIPI events, respects nested virtualization and blocked states, and hands actual reset/SIPI delivery off to core vCPU helpers.

### MMIO/MSR/vAPIC/PV EOI interfaces

- LAPIC MMIO accesses are served through `apic_mmio_read()` and `apic_mmio_write()`, which enforce enable/mode checks, quirks for the LAPIC MMIO hole, and 32-bit aligned write semantics.
- x2APIC MSRs and Hyper-V PV vAPIC MSRs share the `kvm_lapic_msr_read()` and `kvm_lapic_msr_write()` backend, with `APIC_ICR` treated specially as a 64-bit register.
- `kvm_lapic_sync_from_vapic()` imports TPR and PV EOI state from guest memory on exit, while `kvm_lapic_sync_to_vapic()` exports TPR/highest IRR/highest ISR and enables PV EOI only when KVM considers it safe.

## Dependencies

- The file depends on KVM core state from `linux/kvm_host.h` and the local x86 KVM headers `irq.h`, `ioapic.h`, `x86.h`, `xen.h`, `cpuid.h`, `hyperv.h`, and `smm.h`.
- It relies heavily on APIC register and bitfield definitions from `asm/apic.h` and `asm/apicdef.h`.
- Timing depends on `hrtimer`, `ktime`, `rdtsc()`, TSC scaling helpers, and host delay helpers such as `__delay()` and `ndelay()`.
- Many behavioral edges are delegated through `kvm_x86_call(...)` or `kvm_x86_ops`, including interrupt delivery, APICv ISR updates, APIC access page support, hardware timer programming, nested event checks, and vCPU SIPI delivery.
- The file uses kernel concurrency primitives extensively: atomics with acquire/release semantics, static keys, RCU, mutexes, preemption disabling, and memory barriers (`smp_wmb`, `smp_rmb`).

## Integration Points

- The LAPIC object integrates with KVM's vCPU lifecycle via `kvm_create_lapic()`, `kvm_free_lapic()`, `kvm_lapic_reset()`, `kvm_apic_accept_events()`, and timer migration helpers.
- Interrupt routing integrates with in-kernel irqchip, I/O APIC, split irqchip userspace EOIs, posted interrupts, APICv, and Hyper-V SynIC behavior.
- APIC mode and state integrate with userspace APIs through APIC state get/set, x2APIC MSR emulation, base MSR writes, and KVM quirks such as `KVM_CAP_X2APIC_API`-related broadcast behavior.
- vAPIC and PV EOI support integrate with guest-shared memory using `gfn_to_hva_cache`, making guest memory coherency and cached GPA translations part of the LAPIC fast path.
- APIC access page management integrates with memslot management, including a one-way inhibit path once KVM decides the optimized APIC access page should no longer be used.

## Risks

- APIC map optimization is intentionally disabled on several aliasing conditions; correctness depends on conservative fallback to full scans. Bugs here would misroute interrupts or incorrectly leave APICv enabled.
- Several paths rely on cached hints (`irr_pending`, `highest_isr_cache`, `apicv_active`) and explicit comments acknowledge races or stale views. Those caches are performance-critical but fragile if state transitions are not ordered correctly.
- Timer logic mixes host monotonic time, guest-visible TSC, timer advancement, and optional hardware timers. That combination is prone to skew, double-delivery, or starvation bugs if transitions between software and hardware timer modes are mishandled.
- xAPIC/x2APIC compatibility handling contains deliberate quirks for hotplug, broadcast rewriting, and legacy userspace compatibility. Those quirks reduce architectural purity and increase the chance of surprising behavior when userspace changes APIC identity or routing assumptions.
- PV EOI and vAPIC synchronization depend on guest memory reads/writes succeeding at the right time; failures silently disable optimizations, but any incorrect enablement could suppress required EOIs.

## Test/Build Signals

- Build-time signals are strong: the file is guarded by standard kernel includes, uses `EXPORT_SYMBOL_FOR_KVM_INTERNAL`, and contains compile-time or configuration-sensitive branches for `CONFIG_KVM_IOAPIC`, `CONFIG_X86_64`, and architecture capability hooks.
- Runtime self-checking is extensive: `WARN_ON_ONCE`, `KVM_BUG_ON`, `BUG_ON`, ratelimited logging, tracepoints, and static key transitions all signal invariants that matter in debug or production kernels.
- There are no standalone tests in the file; the main validation signals are tracepoints, warning paths, and the fact that most externally visible behavior is exercised indirectly through KVM interrupt injection, APIC state migration, LAPIC timer operation, and x2APIC MSR emulation.
