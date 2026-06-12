# Research: sources/linux/arch/mips/kernel/irq_txx9.c

## Purpose
This file implements interrupt controller support for Toshiba TXx9 SoCs. It maps the IRC block, tracks per-line priority and trigger mode, and exposes a Linux `irq_chip` plus a helper for reading the currently active TXx9 IRQ.

## Important APIs/Data Structures
- `struct txx9_irc_reg` models the MMIO layout of the TXx9 interrupt controller.
- `txx9irq[]` stores software copies of each line's priority level and mode.
- `txx9_irq_chip` defines mask, ack, unmask, and trigger-type operations.
- `txx9_irq()` returns the active IRQ number decoded from the controller status register.

## Control Flow
- `txx9_irq_init()` maps the controller, seeds default priority/mode values, attaches `handle_level_irq` handlers, masks all lines, zeroes mode registers, and enables the controller.
- `txx9_irq_set_type()` updates the hardware trigger mode and caches it in `txx9irq[]`.
- `txx9_irq_mask_ack()` masks the line and clears edge detection state when the mode is edge-triggered.
- `txx9_irq_set_pri()` lets board code adjust the cached priority level used on later unmask operations.

## Dependencies
- Depends on TXx9-specific constants from `<asm/txx9irq.h>` and MMIO access via raw read/write helpers.
- Uses the generic IRQ subsystem for chip registration and flow handlers.

## Integration Points
- Board code initializes the controller with `txx9_irq_init()` and can tune priorities through `txx9_irq_set_pri()`.
- The low-level platform IRQ dispatcher can use `txx9_irq()` to translate the controller's current-status register into a Linux IRQ number.

## Risks
- Priority and mode are maintained partly in software state, so desynchronization between `txx9irq[]` and hardware would cause surprising behavior.
- The status decoding logic in `txx9_irq()` returns `-1` on no interrupt and assumes the CSR layout is valid for the deployed TXx9 variant.

## Test/Build Signals
- Initialization should leave all lines registered and masked until explicitly enabled.
- Runtime testing should cover both level and edge-triggered lines plus priority changes through `txx9_irq_set_pri()`.
