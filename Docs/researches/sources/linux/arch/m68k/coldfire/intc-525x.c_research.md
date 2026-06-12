# Research: sources/linux/arch/m68k/coldfire/intc-525x.c

## Purpose
This file supports the second interrupt controller on ColdFire 525x systems, focusing on GPIO interrupts with separate rising and falling edge enable bits.

## Important APIs/Data Structures
- `intc2_irq_gpio_mask()` / `intc2_irq_gpio_unmask()`: toggle rising/falling enable bits in `MCFSIM2_GPIOINTENABLE` based on `irqd_get_trigger_type()`.
- `intc2_irq_gpio_ack()`: clears pending edge bits in `MCFSIM2_GPIOINTCLEAR`.
- `intc2_irq_gpio_set_type()`: validates that only edge-triggered modes are used.
- `intc2_irq_gpio_chip`: `irq_chip` with explicit type handling.
- `mcf_intc2_init()`: programs `MCFINTC2_INTBASE` and registers IRQ handlers for `MCF_IRQ_GPIO0` through `MCF_IRQ_GPIO6`.

## Control Flow
Initialization sets the vector base for the second controller and installs `intc2_irq_gpio_chip` plus `handle_edge_irq` for the supported GPIO interrupts. Runtime mask/unmask/ack paths inspect the currently configured trigger type and update either the lower rising-edge bitfield or the upper falling-edge bitfield, or both for dual-edge operation.

## Dependencies
The file depends on 525x-specific interrupt register semantics from `<asm/mcfsim.h>` and on the generic IRQ core's trigger-type bookkeeping.

## Integration Points
Like `intc-5249.c`, this file extends the primary interrupt path with a family-specific GPIO interrupt bank. It plugs into Linux IRQ configuration more cleanly because it honors trigger-type selection.

## Risks
Only edge-triggered modes are accepted; passing any level-triggered type yields `-EINVAL`. Correct behavior depends on consumers configuring the IRQ type before unmasking so that the right enable bits are manipulated.

## Test/Build Signals
- Built only for 525x kernels.
- Runtime validation includes correct rising, falling, and both-edge behavior on GPIO IRQs and correct vector-base programming for the secondary controller.
- No self-tests exist.
