# Research: sources/linux/arch/m68k/coldfire/intc-2.c

## Purpose
This file implements interrupt-controller support for ColdFire families that use the newer 63-source INTC block plus Edge Port external interrupts. It handles masking, unmasking, startup priority assignment, edge-port ack logic, and IRQ type programming.

## Important APIs/Data Structures
- `intc_irq_mask()` / `intc_irq_unmask()`: manipulate per-controller IMRL/IMRH bits.
- `intc_irq_ack()`: acknowledges Edge Port interrupts through `MCFEPORT_EPFR`.
- `intc_irq_startup()`: lazily assigns an interrupt level/priority in the ICR register and enables Edge Port input routing for external lines.
- `intc_irq_set_type()`: programs Edge Port trigger modes and switches to `handle_edge_irq` for edge-triggered requests.
- `intc_irq_chip` and `intc_irq_chip_edge_port`: separate `irq_chip` instances for ordinary versus external interrupts.
- `init_IRQ()`: top-level setup that masks all sources and installs chips/handlers for the whole vector range.

## Control Flow
Boot-time initialization in `init_IRQ()` masks controller state, iterates through vector numbers, chooses the edge-port-specific chip for `EINT1..EINT7`, and defaults all handlers to level-high. On first activation of an IRQ, `intc_irq_startup()` assigns a unique descending priority value if the ICR slot was still zero, configures Edge Port input bits for external lines, and unmasks the interrupt. Runtime masking and unmasking update IMR bits based on vector number and controller bank.

## Dependencies
The file depends on INTC and Edge Port register definitions from `<asm/mcfsim.h>`, IRQ core APIs, and vector-base macros from `<asm/coldfire.h>` and `<asm/traps.h>`. It also conditionally supports either one or two INTC blocks via `MCFICM_INTC1`.

## Integration Points
This implementation is selected by the ColdFire Makefile for families such as 523x, 527x, 528x, and 54xx. Higher-level IRQ dispatch reaches it through `init_IRQ()` and generic `handle_level_irq` / `handle_edge_irq`.

## Risks
Priorities are allocated by decrementing a static byte, so assumptions about one-time startup and available priority space are baked in. External interrupts share special semantics through the Edge Port, and incorrect trigger programming would lead to missed or repeated interrupts.

## Test/Build Signals
- Built for the SoC families wired to `intc-2.o`.
- Runtime success signals include working IRQ delivery, functioning edge-triggered external lines, and no stuck masked sources after startup.
- There are no self-tests; validation is hardware interrupt behavior across both internal and Edge Port lines.
