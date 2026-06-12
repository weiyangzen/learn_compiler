# Research: sources/linux/arch/m68k/mac/psc.c

## Purpose
This file handles the Apple Peripheral System Controller (PSC) used on AV-era Macintosh models to route non-VIA I/O such as Ethernet, SCC, and DMA-related functions.

## Important APIs/Data Structures
The main shared state is the exported `volatile __u8 *psc` base pointer. Public APIs are `psc_init()`, `psc_register_interrupts()`, `psc_irq_enable()`, and `psc_irq_disable()`. Private helpers include `psc_debug_dump()`, `psc_dma_die_die_die()`, and the chained handler `psc_irq()`.

## Control Flow
`psc_init()` only activates for `MAC_MODEL_C660` and `MAC_MODEL_Q840`. It maps the fixed `PSC_BASE`, kills all DMA channels through repeated control/command writes, optionally prints debug register state, and then masks and clears all interrupt groups from offsets `0x30` to `0x60`. `psc_register_interrupts()` attaches the same `psc_irq()` logic to autovector levels 3 through 6 with different handler data offsets. On interrupt, `psc_irq()` reads `IFR` and `IER` for the selected bank, filters active low four bits, acknowledges each asserted child by writing the bit back, and forwards the synthesized child IRQs through `generic_handle_irq()`. Enable and disable calls compute the correct PSC bank from `IRQ_SRC(irq)` and program the corresponding IER bit.

## Dependencies
Dependencies are Mac model selection, PSC register macros from `<asm/mac_psc.h>`, generic IRQ chaining, and trap support for the included `<asm/traps.h>` debugging context.

## Integration Points
`config.c` detects PSC-capable machines, `macints.c` routes source groups 3-6 to PSC when `psc` is non-null, and device drivers for PSC-backed peripherals implicitly rely on this file for interrupt delivery. The exported `psc` pointer also allows external drivers to program PSC registers directly.

## Risks
The comments explicitly state incomplete understanding of some PSC interrupt lines and DMA semantics. The initialization aggressively disables DMA across nine channels using values borrowed from another driver, so mistakes here could interfere with hardware bring-up. Debug is permanently enabled by `#define DEBUG_PSC`, which can increase log noise on supported machines.

## Test/Build Signals
Build signal: successful export of `psc` and registration of chained handlers for levels 3-6. Runtime signals are AV-Mac detection, expected debug dumps, absence of spurious PSC interrupts after masking, and correct delivery of SCC/MACE-related IRQs.
