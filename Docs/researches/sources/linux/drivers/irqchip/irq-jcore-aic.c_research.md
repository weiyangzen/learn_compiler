# Research: sources/linux/drivers/irqchip/irq-jcore-aic.c

## Purpose
This file implements the J-Core SoC AIC1/AIC2 interrupt controller. It provides a legacy irqdomain and a wrapper handler that can route each interrupt to percpu or simple handling at runtime.

## Important APIs/Data Structures
The static `jcore_aic` irqchip provides dummy mask/unmask callbacks because hardware lacks per-interrupt mask controls. `handle_jcore_irq()` selects `handle_percpu_devid_irq()` when the IRQ is marked percpu and `handle_simple_irq()` otherwise. `jcore_aic_irqdomain_ops` maps one-cell hwirqs.

## Control Flow
OF init chooses the minimum hwirq range based on AIC1 versus AIC2, initializes AIC1 priority registers for each present CPU when needed, installs dummy irqchip callbacks, allocates descriptors for the hardware range, and creates a legacy irqdomain. Per-IRQ mapping assigns the shared irqchip and wrapper handler.

## Dependencies
The driver depends on OF address parsing for per-CPU AIC1 priority registers, CPU iteration, irqdomain legacy allocation, and core IRQ descriptor APIs.

## Integration Points
`IRQCHIP_DECLARE()` entries bind `jcore,aic1` and `jcore,aic2`. Interrupt users map through one-cell domain specs, and percpu behavior is determined later by request flags rather than by firmware data.

## Risks
The controller cannot mask individual interrupts, so dummy callbacks satisfy framework requirements but do not affect hardware state. AIC1 priority setup must map every present CPU's register block. The domain relies on legacy descriptor allocation starting at the hardware minimum.

## Test/Build Signals
Build signals are J-Core/OF irqchip support. Runtime signals include the initialization message, successful AIC1 per-CPU priority writes, correct wrapper selection for percpu versus non-percpu IRQs, and successful descriptor/domain allocation.
