# Research: sources/linux/arch/x86/kvm/ioapic.h

## Purpose
This header defines the x86 KVM in-kernel IOAPIC state layout, constants, notifier interfaces, and callable entry points used by IRQ routing, LAPIC EOI handling, PIT/PIC integration, and userspace irqchip save/restore.

## Important APIs/data structures
- `union kvm_ioapic_redirect_entry` models a hardware redirection-table entry including vector, delivery mode, trigger mode, mask, and `remote_irr`.
- `struct rtc_status` tracks which vCPUs currently hold a pending RTC interrupt and which vector was sent.
- `struct kvm_ioapic` stores redirection entries, pending IRR state, lock, delayed EOI reinjection work, per-pin line-state bookkeeping, and the IRQ mask-notifier list.
- `struct kvm_irq_mask_notifier` is the callback contract used by PIT/other users to watch masking changes.
- Public APIs cover init/destroy, set/get state, set IRQ, EOI updates, notifier registration, and IOAPIC vector scanning.

## Control flow
- The header encodes two main flows: IRQ delivery into the IOAPIC via `kvm_ioapic_set_irq()`, and EOI/scan maintenance via `kvm_ioapic_update_eoi()` and `kvm_ioapic_scan_entry()`.
- The notifier APIs show a second path where device emulation or irqfd resamplers observe mask transitions independently of IRQ injection.
- `ioapic_in_kernel()` is a trivial inline wrapper over `irqchip_full()`, letting callers cheaply branch on in-kernel IOAPIC availability.

## Dependencies
- Depends on `linux/kvm_host.h`, `kvm/iodev.h`, and `irq.h`.
- The functional body is guarded by `CONFIG_KVM_IOAPIC`, while some generic scan helpers remain visible unconditionally for callers.

## Integration points
- `irq.c` uses the routing, scan, and irqchip save/restore APIs.
- PIT and PIC code use the mask-notifier contract.
- LAPIC code calls the EOI update function when interrupt completion needs to be reflected into the IOAPIC model.

## Risks
- Structure fields such as `irr_delivered`, `rtc_status`, and `mask_notifier_list` are coordination points across multiple files; incorrect assumptions about their lifetime or locking will break interrupt correctness.
- The header exports hardware-like bitfield layout for redirection entries, so any ABI/layout drift would affect both emulation and userspace state migration.

## Test/build signals
- `CONFIG_KVM_IOAPIC` gating and the dedicated init/destroy/get/set APIs make it straightforward to compile-test both full IRQ-chip and reduced configurations.
- The constants document the hardware contract explicitly, which reduces ambiguity for tests around MMIO register behavior.
