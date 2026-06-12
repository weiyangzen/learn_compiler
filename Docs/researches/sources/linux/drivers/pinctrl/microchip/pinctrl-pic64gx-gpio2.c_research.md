# Research: sources/linux/drivers/pinctrl/microchip/pinctrl-pic64gx-gpio2.c

## Purpose

This file implements the PIC64GX GPIO2 pinctrl driver. It exposes a small set of mux groups and functions backed by one MMIO regmap register, allowing GPIO2 pins to select peripheral ownership.

## Important APIs/Data Structures

- `PIC64GX_PINMUX_REG` is the single mux register programmed by the driver.
- `pic64gx_gpio2_regmap_config` defines a 32-bit MMIO regmap with 4-byte stride.
- `struct pic64gx_gpio2_pinctrl` stores device, regmap, descriptor, and registered pinctrl device.
- `struct pic64gx_gpio2_pin_group` stores group name, pin array, pin count, and bit mask.
- `struct pic64gx_gpio2_function` maps function names to group lists.
- Static tables define pins and functions for GPIO, MDIO0/1, SPI0, CAN0/1, PCIe, QSPI, UART2/3/4, and related groups.
- `pic64gx_gpio2_pinmux_set_mux()` writes the selected group mask to the mux register.

## Control Flow

- Probe maps platform resource 0 with `devm_platform_ioremap_resource()`, wraps it in a regmap, fills the pinctrl descriptor, and registers pinctrl.
- Pinctrl callbacks enumerate groups and return each group's pins.
- Pinmux callbacks enumerate functions, return each function's group names, and program mux selection.
- `.set_mux` writes the selected group's mask into `PIC64GX_PINMUX_REG`; the GPIO group uses mask zero.

## Dependencies

- Linux pinctrl, pinmux, platform-driver, regmap-mmio, OF, and I/O resource APIs.
- Kconfig selection through `CONFIG_PINCTRL_PIC64GX`, which selects `REGMAP_MMIO` and `GENERIC_PINCONF`.
- Device-tree resource and compatible string `microchip,pic64gx-pinctrl-gpio2`.

## Integration Points

- Peripheral drivers use pinctrl states referencing the function and group names defined in this table.
- Device-tree nodes bind via `microchip,pic64gx-pinctrl-gpio2`.
- The driver registers only pinctrl/pinmux operations; it does not register a GPIO chip despite the GPIO2 name.

## Risks

- `.set_mux` writes a full register value rather than masked update bits, so group masks must represent the complete desired mux state.
- GPIO selection is represented by zero mask; any nonzero stale bits are cleared only when the GPIO group is selected.
- There is no pinconf implementation in this file, so electrical pad configuration is outside this driver's surface.
- Table-level group/function errors can route multiple peripherals incorrectly because the hardware selection is compacted into one register.

## Test/Build Signals

- Build signal: compiled when `CONFIG_PINCTRL_PIC64GX` is enabled.
- Probe signal: resource mapping and regmap creation must succeed for compatible `microchip,pic64gx-pinctrl-gpio2`.
- Runtime signal: selecting function groups should update `PIC64GX_PINMUX_REG` to the group's mask value.
- Debug signal: pinctrl group/function enumeration should list all static PIC64GX GPIO2 groups.
