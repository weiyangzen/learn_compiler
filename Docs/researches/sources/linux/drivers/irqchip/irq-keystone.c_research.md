# Research: sources/linux/drivers/irqchip/irq-keystone.c

## Purpose
This file implements the Texas Instruments Keystone IRQ controller, which exposes 28 source bits from a syscon register behind one parent interrupt.

## Important APIs/Data Structures
`struct keystone_irq_device` stores device pointer, embedded irqchip, software mask, parent IRQ, child irqdomain, regmap, register offset, and workaround lock. The irqchip callbacks update the software mask and acknowledge with a no-op.

## Control Flow
Probe obtains the syscon register and offset from `ti,syscon-dev`, gets the parent IRQ, initializes all sources as masked, creates a 28-line linear irqdomain, initializes a lock, requests the parent IRQ, and clears all source bits. The handler reads pending bits, writes them back to clear, shifts out reserved low bits, filters by software mask, and dispatches each unmasked source through the domain under `wa_lock`.

## Dependencies
The driver depends on platform driver infrastructure, OF matching, syscon/regmap access, irqdomain, requested IRQ handlers, and Keystone source-bit layout.

## Integration Points
The platform driver matches `ti,keystone-irq`. Child devices use one-cell irqdomain mapping. The parent IRQ is a normal requested IRQ rather than a chained handler.

## Risks
Mask state is software-only; pending hardware bits are cleared in the handler regardless of mask state before filtered dispatch. The reserved low four bits are removed by shifting, so firmware and hardware source numbering must match `BIT_OFS`. Remove explicitly disposes mappings before removing the domain.

## Test/Build Signals
Build requires module, platform, regmap/syscon, and OF support. Runtime signals include the "irqchip registered" info message, correct handling of 28 sources, no regmap read/write debug failures, and no spurious hwirq warnings under normal operation.
