# Research: sources/linux/arch/x86/kvm/irq.h

## Purpose
This header defines x86 KVM's generic in-kernel IRQ-chip interface, especially the PIC-facing structures and the mode-query helpers that tell callers whether a full, split, or absent in-kernel IRQ chip is active.

## Important APIs/data structures
- `struct kvm_kpic_state` captures master/slave PIC register state such as IRR, IMR, ISR, priority rotation, ELCR, and initialization flags.
- `struct kvm_pic` wraps both PIC halves, lock state, output level, PIO devices, and per-pin IRQ source state.
- Public APIs expose PIC init/destroy, IRQ delivery, irqchip save/restore, default routing setup, and timer migration/injection helpers.
- Inline mode helpers `irqchip_full()`, `pic_in_kernel()`, `irqchip_split()`, and `irqchip_in_kernel()` define the canonical tests for IRQ-chip mode.

## Control flow
- The header indicates a layered flow where callers first determine IRQ-chip mode, then choose PIC/IOAPIC-specific paths or userspace fallbacks.
- Timer delivery helpers are grouped here because PIT and APIC timer migration depend on the same high-level interrupt orchestration layer.
- The `irqchip_full()` and related helpers use `smp_rmb()` to pair with a write-side barrier when IRQ-chip mode changes, making these mode checks part of the concurrency contract.

## Dependencies
- Depends on `linux/kvm_host.h`, `linux/hrtimer.h`, `kvm/iodev.h`, and LAPIC definitions.
- PIC-specific definitions are behind `CONFIG_KVM_IOAPIC`, but mode helpers remain available even when PIC/IOAPIC emulation is compiled out.

## Integration points
- `irq.c` is the main consumer of the mode helpers and public prototypes.
- `i8259.c` provides the implementation for the PIC structures and functions declared here.
- LAPIC and timer code use the migration and pending-timer helper declarations.

## Risks
- Callers rely on the mode helpers for correctness, not just performance; using the wrong helper in split-vs-full mode can choose the wrong interrupt path.
- The header exposes internal PIC state layout used for save/restore, so structure drift affects migration and ioctl compatibility.

## Test/build signals
- Explicit config guards and fallback inline definitions support compile coverage across different KVM feature combinations.
- The read barriers in mode helpers are a strong signal that IRQ-chip mode is updated concurrently and should be reviewed carefully in tests that change VM IRQ-chip configuration.
