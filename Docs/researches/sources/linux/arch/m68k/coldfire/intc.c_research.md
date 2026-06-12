# Research: sources/linux/arch/m68k/coldfire/intc.c

## Purpose
This file implements the legacy ColdFire interrupt controller used on older parts with a single IMR register. It provides generic mask/unmask helpers, an autovector helper for external interrupts, and installs a level-triggered `irq_chip` across the IRQ space.

## Important APIs/Data Structures
- `mcf_irq2imr[]`: global mapping from Linux IRQ numbers to IMR bit positions.
- `mcf_setimr()` / `mcf_clrimr()`: set or clear one IMR bit, with 16-bit or 32-bit implementations depending on the SoC.
- `mcf_maskimr()`: bulk-mask helper used during initialization.
- `mcf_autovector()`: enables autovector mode for external IRQs in `MCFSIM_AVR`.
- `intc_irq_mask()` / `intc_irq_unmask()`: Linux IRQ-layer wrappers around `mcf_irq2imr[]`.
- `init_IRQ()`: masks all sources and assigns `intc_irq_chip` plus `handle_level_irq` to every IRQ.

## Control Flow
Boot-time setup calls `init_IRQ()`, which masks the full IMR and then iterates over every IRQ to install the chip and default level-high handler. Drivers or BSP code may populate `mcf_irq2imr[]` and call `mcf_autovector()` separately when needed. Runtime mask and unmask only act when the mapping array entry is non-zero.

## Dependencies
The file depends on ColdFire system-integration module register definitions and on external code populating `mcf_irq2imr[]`, since the controller cannot infer hardware-to-IMR mapping itself.

## Integration Points
Older BSP files such as `m5206.c`, `m5307.c`, and `m5407.c` call helpers like `mcf_mapirq2imr()` or `mcf_autovector()` to prepare the mapping this file consumes. This file is therefore the generic backend for several family-specific setup files.

## Risks
The design assumes out-of-band mapping setup, so an uninitialized `mcf_irq2imr[]` entry silently makes an IRQ impossible to mask or unmask through the controller. `intc_irq_set_type()` is a stub returning success, so the controller layer ignores trigger-type requests.

## Test/Build Signals
- Built for older ColdFire families selected in the Makefile.
- Runtime validation is successful delivery and masking of timer/UART/external interrupts once BSP code has filled the mapping.
- No self-tests exist.
