# Research: sources/linux/drivers/pinctrl/pinctrl-microchip-sgpio.c

## Purpose

This file implements the Microchip/Microsemi serial GPIO pinctrl and GPIO driver for Luton, Ocelot, and Sparx5-style SGPIO blocks. It registers separate input and output banks, configures serial bitstream width and clocking, controls output source bits, reads input data, and optionally exposes input-bank GPIO interrupts on Sparx5.

## Important APIs/Data Structures

- `struct sgpio_properties` describes architecture variant, supported flags, and logical register offsets.
- `struct sgpio_priv` stores device state, input/output banks, bit count, enabled port mask, bus clock, regmap, variant properties, spinlock, and single-shot mutex.
- `struct sgpio_bank` combines one bank's GPIO chip and pinctrl descriptor with input/output identity.
- `struct sgpio_port_addr` translates linear GPIO numbers to SGPIO port and bit positions.
- `sgpio_confops`, `sgpio_pmx_ops`, and `sgpio_pctl_ops` expose generic pinconf, a single `gpio` function, and one group per pin.
- `microchip_sgpio_irqchip` implements mask, ack, unmask, and trigger-type selection for input-bank IRQs.

## Control Flow

Probe resets the optional switch reset, gets the clock, validates `bus-frequency`, creates an Ocelot regmap from the MMIO resource, selects match-data properties, parses `microchip,sgpio-port-ranges`, requires exactly two child banks, and registers each bank. Bank registration determines `ngpios`, derives `bitcount`, builds pin descriptors named by input/output, registers pinctrl, initializes a GPIO chip, and, for the input bank on IRQ-capable hardware, wires a chained IRQ chip and disables all individual pin interrupts. After both banks are registered, probe verifies equal GPIO counts, configures bitstream width, programs the SGPIO clock divider, clears all port config registers, and enables selected ports. Output changes update the architecture-specific source field and trigger a single-shot transfer on architectures that need it.

## Dependencies

The driver depends on platform devices, OF/fwnode properties, clocks, optional reset controls, Ocelot regmap resource helpers, regmap, gpiolib, pinctrl/pinconf/pinmux, IRQ core, and architecture match data. Sparx5 IRQ behavior depends on a child-node IRQ resource.

## Integration Points

OF compatibles are `microchip,sparx5-sgpio`, `mscc,luton-sgpio`, and `mscc,ocelot-sgpio`. Child firmware nodes represent the two GPIO banks and supply `ngpios`; the parent supplies `microchip,sgpio-port-ranges` and optional `bus-frequency`. GPIO specifiers use three cells: port, bit, and flags. Pinctrl clients see one synthetic `gpio` function and pin-level groups. Input-bank IRQ consumers use the GPIO IRQ domain when the variant has IRQ support.

## Risks

`microchip_sgpio_of_xlate()` checks `args[0] > SGPIO_BITS_PER_WORD` and `args[1] > priv->bitcount`, which permits values equal to the limits even though valid indices are smaller; callers then get a later `pin > gc->ngpio` check. `priv->bitcount` is set during each bank registration, so both banks must agree on `ngpios`, and the driver verifies that only after both registrations. Single-shot mode temporarily disables auto-repeat and polls up to 60 ms, so output set latency can be high. IRQ setup only applies to the input bank and only when variant flags indicate support.

## Test/Build Signals

Build signals include Ocelot MFD/regmap helpers, reset, clock, GPIO, IRQ, and pinctrl support. Runtime tests should cover all three compatibles, invalid and valid port ranges, exactly two child banks, equal bank sizes, GPIO xlate from port/bit pairs, output set/get with single-shot updates, input reads, SGPIO clock divider validation, and Sparx5 interrupt mask/ack/unmask/type handling.
