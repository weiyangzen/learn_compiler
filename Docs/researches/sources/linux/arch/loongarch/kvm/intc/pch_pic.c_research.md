# Research: sources/linux/arch/loongarch/kvm/intc/pch_pic.c

## Purpose
This file emulates the LoongArch PCH PIC platform interrupt controller and exposes it both as an MMIO device and as the default KVM GSI routing target. It also bridges MSI traffic either into EIOINTC or DMSINTC depending on the address range.

## Important APIs/Data Structures
The main functions are `pch_pic_set_irq()`, `pch_msi_set_irq()`, `loongarch_pch_pic_read()`, `loongarch_pch_pic_write()`, `kvm_setup_default_irq_routing()`, and the device hooks `kvm_pch_pic_create()`, `kvm_pch_pic_init()`, `kvm_pch_pic_destroy()`, `kvm_pch_pic_get_attr()`, and `kvm_pch_pic_set_attr()`. The state resides in `struct loongarch_pch_pic` with fields such as `irr`, `isr`, `mask`, `edge`, `polarity`, `route_entry[]`, and `htmsi_vector[]`.

## Control Flow
External line injection calls `pch_pic_set_irq()`, which updates IRR and then evaluates whether the interrupt should transition into ISR based on masking and trigger mode. When ISR changes, `pch_pic_update_irq()` forwards the routed vector into EIOINTC. MMIO writes mutate controller registers and may batch update IRQ state when masks or clear bits change. On create, the file also seeds default GSI routing entries that map pins 0..`KVM_IRQCHIP_NUM_PINS-1` to the in-kernel irqchip.

## Dependencies
It depends on EIOINTC delivery, optional DMSINTC MSI routing, KVM MMIO bus registration, IRQ-routing core APIs, and the routing callbacks defined in `irqfd.c`. Register layout constants come from `<asm/kvm_pch_pic.h>`.

## Integration Points
`irqfd.c` routes userspace IRQ and MSI injection into this device, `vm.c` considers it mandatory for an in-kernel irqchip, and guest accesses hit the `KVM_MMIO_BUS` region registered here. MSI handling also integrates with DMSINTC when message interrupts are enabled.

## Risks
Trigger-mode semantics are subtle: edge-triggered lines ignore deassert writes until explicit clear, which can surprise userspace models. The controller is initialized with only 32 active IRQ descriptors even though some helper comments mention a wider pin range, so assumptions about pin count must stay aligned with constants and routing setup.

## Test/Build Signals
`pch_pic_read_exits` and `pch_pic_write_exits` provide runtime counters. Validation includes correct MMIO register semantics, correct default GSI routing, and proper MSI forwarding into either EIOINTC or DMSINTC.
