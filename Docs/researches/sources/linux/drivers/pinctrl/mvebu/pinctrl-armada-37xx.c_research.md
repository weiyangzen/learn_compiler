# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-armada-37xx.c

## Purpose

This file implements the standalone Armada 37xx pinctrl, GPIO, IRQ, and suspend/resume driver. Unlike older MVEBU Armada files, it does not feed static MPP tables to the shared MVEBU core; it implements its own pinctrl, pinmux, gpiolib, IRQ-chip, and power-management logic.

## Important APIs/Data Structures

- Register offsets such as `OUTPUT_EN`, `INPUT_VAL`, `OUTPUT_VAL`, `OUTPUT_CTL`, `SELECTION`, `IRQ_EN`, `IRQ_POL`, `IRQ_STATUS`, and `IRQ_WKUP` define the hardware register layout.
- `struct armada_37xx_pin_group` describes pin groups, register masks/values, functions, and optional extra pin ranges.
- `struct armada_37xx_pin_data` selects north-bridge or south-bridge group tables and pin counts.
- `struct armada_37xx_pinctrl` holds runtime device, regmap, pin/group/function tables, GPIO chip, IRQ domain data, and suspend state.
- `armada_37xx_nb_groups` and `armada_37xx_sb_groups` define the north-bridge and south-bridge groups.
- `armada_37xx_pmx_ops`, `armada_37xx_pctrl_ops`, `armada_37xx_pinconf_ops`, and `armada_37xx_gpiolib_chip` expose pinctrl, pinmux, pinconf, and GPIO callbacks.
- `armada_37xx_irqchip` implements GPIO interrupt handling.

## Control Flow

- Probe maps the MMIO resource, creates a regmap, allocates runtime state, gets bridge-specific match data, registers pinctrl, registers the GPIO chip, and stores driver data.
- `armada_37xx_pinctrl_register()` builds pin descriptors, fills group pin arrays, derives function tables from groups, and registers the pinctrl device.
- Pinmux selection writes group-specific selection bits after matching a requested function name to a group function slot.
- GPIO callbacks control output enable, output value, input value, and direction through regmap updates.
- IRQ registration wires a chained IRQ handler, IRQ chip callbacks, wake support, edge/level type programming, and software polarity swapping for both-edge emulation.
- Suspend saves selection, output, IRQ, and wake-related registers; resume restores them.

## Dependencies

- Linux pinctrl, pinmux, pinconf, gpiolib, irqdomain/chained IRQ, regmap-mmio, OF, platform-driver, and PM sleep APIs.
- Kconfig selection through `CONFIG_PINCTRL_ARMADA_37XX`, which selects generic pinconf, pinmux, pinconf, and syscon support.
- Device-tree compatible strings `marvell,armada3710-sb-pinctrl` and `marvell,armada3710-nb-pinctrl`.

## Integration Points

- North-bridge and south-bridge pinctrl instances bind independently through OF match data.
- GPIO consumers use the registered GPIO chip; IRQ consumers use the GPIO IRQ domain/chip path.
- Pinctrl consumers select functions derived dynamically from group definitions.
- System suspend/resume flows depend on this driver preserving pin, GPIO, and IRQ register state.

## Risks

- Both-edge interrupt support is implemented by polarity swapping based on sampled input; missed edges are possible if signals change during handling.
- Group/function tables are transformed at probe time, so allocation failures or duplicate function accounting errors break registration.
- Extra pin ranges in group definitions require careful pin-array construction.
- Suspend/resume state coverage must match all registers that firmware or low-power entry can disturb.
- The driver has multiple roles in one file, so pinmux, GPIO, IRQ, and PM changes can interact.

## Test/Build Signals

- Build signal: `CONFIG_PINCTRL_ARMADA_37XX` should compile this standalone object without requiring `pinctrl-mvebu.o`.
- Probe signal: north-bridge and south-bridge compatible nodes should bind to driver `armada-37xx-pinctrl`.
- Runtime signal: pinctrl function selection, GPIO direction/value operations, and GPIO IRQ triggering should all work from the same registered device.
- PM signal: suspend/resume testing should verify mux selections, GPIO values, IRQ masks, wake configuration, and output control persist correctly.
