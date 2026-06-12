# Research: sources/linux/arch/x86/kvm/lapic.h

## Purpose

`lapic.h` is the public local-APIC interface for KVM x86. It defines the main LAPIC state structures, mode and register-related constants, inline predicates for common LAPIC state tests, and the function prototypes that other KVM x86 code uses to create, manipulate, query, and synchronize the in-kernel LAPIC.

## Important APIs/Data Structures

- `enum lapic_mode` encodes the meaningful APIC base MSR states KVM recognizes: disabled, invalid, xAPIC, and x2APIC.
- `enum lapic_lvt_entry` and `APIC_LVTx(x)` define KVM's abstract indexing of LVT slots and map that index back to architectural register offsets.
- `struct kvm_timer` describes the LAPIC timer contract shared with the implementation:
  - `hrtimer timer` is the software timer backend;
  - `period`, `target_expiration`, `tscdeadline`, and `expired_tscdeadline` capture guest-visible timing state;
  - `timer_mode` and `timer_mode_mask` track whether the guest is running periodic, one-shot, or deadline mode;
  - `timer_advance_ns`, `pending`, and `hv_timer_in_use` support latency tuning and hardware timer fallback.
- `struct kvm_lapic` is the exported state carrier for the implementation. Important fields are the MMIO base, `kvm_io_device` embedding, `lapic_timer`, backing register page, vAPIC cache information, APICv-related state, interrupt bookkeeping fields, guest protection flag, and INIT/SIPI pending state.
- Public operational APIs cover lifecycle (`kvm_create_lapic()`, `kvm_free_lapic()`, `kvm_lapic_reset()`), interrupt flows (`kvm_apic_has_interrupt()`, `kvm_apic_ack_interrupt()`, `kvm_apic_set_irq()`, `kvm_apic_local_deliver()`), state migration (`kvm_apic_get_state()`, `kvm_apic_set_state()`), mode/MSR handling (`kvm_apic_set_base()`, `kvm_x2apic_msr_read()`, `kvm_x2apic_msr_write()`), and vAPIC/PV interfaces (`kvm_lapic_sync_from_vapic()`, `kvm_lapic_sync_to_vapic()`, `kvm_lapic_set_pv_eoi()`).
- The inline helpers are also part of the API surface:
  - `kvm_lapic_set_irr()` updates IRR and the `irr_pending` hint together;
  - `lapic_in_kernel()`, `kvm_apic_hw_enabled()`, `kvm_apic_sw_enabled()`, `kvm_apic_present()`, and `kvm_lapic_enabled()` are the common feature/availability tests used across KVM;
  - `apic_x2apic_mode()`, `kvm_vcpu_apicv_active()`, `kvm_apic_has_pending_init_or_sipi()`, `kvm_apic_init_sipi_allowed()`, and `kvm_lapic_latched_init()` expose important state predicates without requiring callers to know the struct layout;
  - `kvm_apic_mode()` converts raw APIC base bits into `enum lapic_mode`.

## Control Flow

- This header is declarative, but it clearly partitions LAPIC control flow into a few stable phases:
  - allocation/reset/setup through lifecycle APIs;
  - interrupt routing and acceptance through the IRQ-related entry points;
  - APIC register and MSR synchronization through x2APIC/vAPIC accessors;
  - timer mode switching and expiration handling through the timer-related APIs;
  - APICv/EOI synchronization through the APICv and PV EOI helpers.
- The inline helpers also encode the expected call ordering:
  - callers should check `lapic_in_kernel()` before dereferencing LAPIC state when a VM may not use in-kernel LAPIC support;
  - callers should distinguish hardware enable, software enable, and overall presence because KVM tracks them separately;
  - callers setting IRR are expected to update the register bitmap first and only then set `irr_pending`, preserving the race-avoidance rule documented in the helper.
- The prototypes show that LAPIC functionality is not isolated. The module participates in core event requests, irqchip routing, APIC access page setup, Hyper-V vAPIC emulation, and timer backend switching.

## Dependencies

- The header depends on `kvm/iodev.h` because `struct kvm_lapic` embeds `struct kvm_io_device`.
- It depends on APIC architectural definitions from `asm/apic.h`.
- It depends on `linux/kvm_host.h` for `struct kvm`, `struct kvm_vcpu`, memory/cache helpers, and core KVM types.
- It includes `hyperv.h` and `smm.h`, which indicates that LAPIC consumers must account for Hyper-V enlightenments and SMM-related INIT/SIPI restrictions.
- The declarations rely on external kernel timer facilities (`struct hrtimer`, `ktime_t`, `atomic_t`) even though those details are encapsulated inside `struct kvm_timer`.

## Integration Points

- Other KVM x86 components use this header to treat LAPIC as a service module: inject IRQs into it, query whether it has deliverable work, notify it of EOIs, and delegate x2APIC MSR accesses to it.
- The presence of APIC-access-page APIs and vAPIC synchronization APIs shows that LAPIC integrates both with pure software emulation paths and with virtualization accelerators that expose guest-visible APIC state through shared-memory or hardware-assisted mechanisms.
- The Hyper-V-specific MSR APIs and PV EOI registration API show direct integration with paravirtual guest protocols in addition to architectural APIC behavior.
- The inline enablement predicates are a cross-module contract: they hide static-key fast paths and prevent unrelated code from open-coding LAPIC existence checks incorrectly.

## Risks

- `struct kvm_lapic` exposes a large amount of mutable state to the rest of KVM x86. The more fields external code relies on directly, the tighter the coupling becomes and the harder it is to change LAPIC internals safely.
- The header encodes subtle distinctions between "in-kernel LAPIC exists", "APIC hardware enable bit is set", and "APIC software enable bit is set". Callers that collapse those states risk making wrong interrupt-delivery decisions.
- The `irr_pending` contract in `kvm_lapic_set_irr()` is explicitly race-sensitive. Any caller that bypasses the helper or changes the write order could create lost-interrupt or stale-hint bugs.
- APICv and Hyper-V support are represented by simple booleans and helper predicates here, but those booleans front much more complicated synchronization in the implementation. Misuse by callers would be hard to detect at compile time.

## Test/Build Signals

- The header is cleanly guarded with `#ifndef __KVM_X86_LAPIC_H` and standard SPDX metadata.
- It exposes static-key declarations (`kvm_has_noapic_vcpu`, `apic_hw_disabled`, `apic_sw_disabled`), which is a signal that build and runtime behavior depend on kernel jump-label support and matching definitions in the implementation.
- The inline helpers preserve key behavioral invariants in one place, which reduces duplicated logic and is a positive maintainability signal, but there are no direct tests here; correctness is exercised indirectly by any build or runtime path that uses LAPIC creation, IRQ routing, timer handling, x2APIC access, or PV EOI.
