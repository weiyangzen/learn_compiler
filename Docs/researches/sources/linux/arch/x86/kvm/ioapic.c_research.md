# Research: sources/linux/arch/x86/kvm/ioapic.c

## Purpose
This file implements the in-kernel x86 IOAPIC emulator for KVM. It handles MMIO register emulation, redirection-table programming, IRQ delivery to LAPICs, level-triggered EOI handling, RTC-specific coalescing/EOI tracking, and IOAPIC state save/restore.

## Important APIs/data structures
- Central state is `struct kvm_ioapic` with `redirtbl[]`, `irr`, `irr_delivered`, `rtc_status`, `irq_eoi[]`, and `mask_notifier_list`.
- Core IRQ delivery helpers are `ioapic_set_irq()`, `ioapic_service()`, `kvm_ioapic_set_irq()`, and `kvm_ioapic_update_eoi()`.
- MMIO plumbing is provided by `ioapic_read_indirect()`, `ioapic_write_indirect()`, `ioapic_mmio_read()`, and `ioapic_mmio_write()`.
- Lifecycle and save/restore helpers include `kvm_ioapic_init()`, `kvm_ioapic_destroy()`, `kvm_get_ioapic()`, `kvm_set_ioapic()`, and `kvm_ioapic_scan_entry()`.
- RTC handling is tracked with `struct rtc_status` plus helpers like `rtc_irq_eoi_tracking_reset()`, `kvm_rtc_eoi_tracking_restore_all()`, and `rtc_irq_check_coalesced()`.

## Control flow
- Guest MMIO writes select IOREGSEL or update redirection entries; entry updates preserve read-only bits, notify mask listeners, and may immediately rescan IOAPIC-handled vectors.
- External IRQ routing calls `kvm_ioapic_set_irq()`, which updates per-source line state and then `ioapic_set_irq()` decides whether the interrupt is new, coalesced, masked, or deliverable.
- Deliverable interrupts flow through `ioapic_service()` into LAPIC delivery; level-triggered entries set `remote_irr` on successful injection.
- EOIs from LAPICs call `kvm_ioapic_update_eoi()`, clear `remote_irr`, notify ack listeners, and possibly reinject pending level interrupts immediately or through delayed work to avoid storms.
- RTC delivery is special-cased so Windows guests can avoid time drift from coalesced RTC interrupts.

## Dependencies
- Depends on LAPIC destination matching, pending-EOI queries, interrupt delivery helpers, irqfd resampler notification, KVM MMIO bus registration, and generic IRQ notifier infrastructure.
- Uses `spinlock`, delayed work, SRCU, and no-spec array indexing helpers.

## Integration points
- `irq.c` routes IOAPIC GSIs here and uses `kvm_scan_ioapic_irq()`/`kvm_scan_ioapic_routes()` to build per-vCPU EOI interception state.
- PIT and PIC masking logic reuses `kvm_register_irq_mask_notifier()` and `kvm_fire_mask_notifiers()`.
- LAPIC EOI paths call `kvm_ioapic_update_eoi()`.
- Userspace can save/restore IOAPIC state through the irqchip ioctls implemented in `irq.c`.

## Risks
- Level-triggered correctness depends on `remote_irr`, notifier ordering, and stale `irr` cleanup when interrupts were masked and later unmasked.
- The file deliberately drops locks around ack notifications to avoid recursive deadlocks, which increases race sensitivity.
- RTC coalescing is guest-visible and Windows-sensitive; negative `pending_eoi` is treated as corruption and triggers restoration.
- MMIO register writes must preserve hardware-like read-only bits and sanitize array indexes to avoid state corruption.

## Test/build signals
- `trace_kvm_ioapic_set_irq()` and `trace_kvm_ioapic_delayed_eoi_inj()` provide targeted tracepoints.
- `WARN_ON()` guards the RTC pending-EOI accounting.
- Initialization/reset/destroy are explicit and make bus-registration or workqueue behavior easy to validate.
