# Research: sources/linux/drivers/irqchip/irq-meson-gpio.c

## Purpose
This driver implements the Amlogic Meson GPIO interrupt multiplexer. It maps many GPIO hwirqs onto a limited number of hardware IRQ channels, configures mux selection and trigger polarity, and allocates parent GIC interrupts for the selected channels.

## Important APIs/Data Structures
`struct meson_gpio_irq_params` captures SoC-specific hwirq counts, channel counts, edge-both support, register bit offsets, pin selection masks, and operations. `struct meson_gpio_irq_controller` stores parameters, MMIO base, channel-to-parent IRQ array, channel bitmap, and lock. `meson_gpio_irq_chip` delegates parent mask/unmask/eoi/affinity and implements type programming.

## Control Flow
Probe finds the parent domain, maps registers, parses SoC match data and `amlogic,channel-interrupts`, initializes global IRQ enable bits for newer controllers, and creates a hierarchy sized to GPIO hwirq count. Allocation translates a twocell GPIO spec, reserves a free channel under lock, programs the pin mux to route that GPIO to the channel, allocates the channel's parent GIC interrupt, and assigns chip data pointing into `channel_irqs`. Type setting programs controller-specific edge/polarity/both-edge bits and forwards a normalized high-level or rising-edge type to the parent.

## Dependencies
It uses OF irqchip platform registration, hierarchical irqdomains, GIC-style parent specs, MMIO register access, raw spinlocks, and many SoC-specific compatible entries.

## Integration Points
`IRQCHIP_PLATFORM_DRIVER` matches the umbrella `"amlogic,meson-gpio-intc"` and then uses detailed compatible data from `meson_irq_gpio_matches`. GPIO consumers allocate through this domain and are limited by available mux channels, not total GPIO hwirqs.

## Risks
Channel exhaustion returns `-ENOSPC`. Both-edge handling varies by SoC and must match hardware bit layout. `meson_s4_gpio_irq_set_type()` clears a bit in `edge_pol_reg` before reprogramming, so incorrect params can disturb unrelated channels.

## Test/Build Signals
Signals include correct channel allocation/release, `amlogic,channel-interrupts` array length matching `nr_channels`, trigger type behavior across old and new SoCs, and parent GIC specs using the selected channel IRQ.
