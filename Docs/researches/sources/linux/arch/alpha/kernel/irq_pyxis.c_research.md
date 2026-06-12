# Research: sources/linux/arch/alpha/kernel/irq_pyxis.c

## Purpose
This file implements interrupt masking, acknowledgment, and dispatch for the Pyxis interrupt block used on Alpha systems derived from CIA/Pyxis core logic.

## Important APIs/Data Structures
- `cached_irq_mask`: software mirror of enabled Pyxis interrupt bits for IRQs 16-47.
- `pyxis_enable_irq()`, `pyxis_disable_irq()`, `pyxis_mask_and_ack_irq()`: `irq_chip` methods.
- `pyxis_irq_type`: Linux `irq_chip` instance for the Pyxis controller.
- `pyxis_device_interrupt()`: dispatch loop for pending Pyxis bits.
- `init_pyxis_irqs()`: initialization routine that binds Linux IRQ descriptors to the chip.

## Control Flow
Initialization disables all controller interrupts, flushes pending requests, issues a CIA interrupt-ack pulse, and then installs `pyxis_irq_type` on Linux IRQs 16-47 except those masked in `ignore_mask`. Runtime masking/unmasking updates `cached_irq_mask` and writes the Pyxis mask CSR. Acknowledge flow first disables the bit, then writes the request bit to `PYXIS_INT_REQ`, barriers, and reads back the mask CSR to force ordering. `pyxis_device_interrupt()` reads the pending-request CSR, filters it through the enabled mask, and iterates set bits; bit 7 is reserved as the ISA cascade and is forwarded to `isa_device_interrupt()`, while all others dispatch as IRQ `16 + bit`.

## Dependencies
- Pyxis/CIA register definitions from `<asm/core_cia.h>` and `<asm/io.h>`.
- Generic IRQ core APIs from `<linux/irq.h>`.
- Shared Alpha IRQ declarations from `"irq_impl.h"` and `"proto.h"`.

## Integration Points
- Serves as the platform-specific `device_interrupt` front-end for Pyxis-based machine vectors.
- Cascades legacy ISA interrupts into the 8259A path from `irq_i8259.c`.
- Participates in common Alpha IRQ initialization via `init_pyxis_irqs()`.

## Risks
- The controller uses enabled-bit semantics opposite to the i8259 mirror (bit set means enabled), so mixing assumptions across files would be dangerous.
- IRQ numbering assumes Pyxis hardware bits map to Linux IRQs 16-47 with bit 7 as ISA cascade.
- Ordering of mask/request writes is explicitly enforced with barriers and read-backs; changing that risks lost or repeated interrupts.

## Test/Build Signals
- Build signals: requires Pyxis register macros and compiles a dedicated `irq_chip`.
- Runtime signals: failed cascade registration logs `"isa-cascade"` errors; device interrupt failures show up as stuck or missing PCI interrupts.
- No local tests are present; validation is correct interrupt delivery on Pyxis systems.
