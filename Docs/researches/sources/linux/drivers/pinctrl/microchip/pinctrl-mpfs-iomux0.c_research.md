# Research: sources/linux/drivers/pinctrl/microchip/pinctrl-mpfs-iomux0.c

## Purpose

This file implements the PolarFire SoC IOMUX0 pinctrl driver. It selects whether MSS peripherals are routed to MSSIO pads or fabric by programming bit masks in a parent syscon regmap.

## Important APIs/Data Structures

- `struct mpfs_iomux0_pinctrl` stores the device, regmap, pinctrl descriptor, and registered pinctrl device.
- `struct mpfs_iomux0_pin_group` stores a group name, one logical pin, and an IOMUX0 mask.
- `struct mpfs_iomux0_function` maps a function name to its two group choices.
- `mpfs_iomux0_pins` contains logical pins for SPI, I2C, CAN, QSPI, UART, and MDIO selectors.
- `mpfs_iomux0_pin_groups` contains `_mssio` and `_fabric` groups for each selector, where `_fabric` groups carry a mask and `_mssio` groups carry zero.
- `mpfs_iomux0_pinmux_set_mux()` updates `MPFS_IOMUX0_REG` using the selected group's mask.

## Control Flow

- Probe allocates state, obtains the parent node's regmap with `device_node_to_regmap()`, fills the pinctrl descriptor, and registers the pinctrl device.
- Pinctrl group callbacks enumerate static groups and return each group's one-pin array.
- Pinmux function callbacks enumerate functions and return the two group names for each function.
- `.set_mux` looks up the selected group and updates `MPFS_IOMUX0_REG`, setting the group's mask when selecting fabric and clearing it when selecting MSSIO.

## Dependencies

- Parent syscon regmap exposed by the platform device's parent OF node.
- Linux pinctrl, pinmux, platform-driver, regmap, and OF APIs.
- Kconfig/Makefile selection through `CONFIG_PINCTRL_POLARFIRE_SOC`.

## Integration Points

- Device-tree binding uses compatible `microchip,mpfs-pinctrl-iomux0`.
- Peripheral pinctrl states choose function names such as `spi0`, `i2c0`, `uart0`, or `mdio1` and one of the corresponding `_mssio` or `_fabric` groups.
- This driver complements the MSSIO pad-configuration driver, which configures individual MSSIO pads after routing decisions.

## Risks

- Probe logs an error when `device_node_to_regmap()` fails but does not immediately return, so later regmap use depends on the stored error pointer not being exercised before failure is noticed elsewhere.
- Every group reports one pin; mistakes in group-to-pin mapping could make debug output and pinctrl ownership misleading.
- `_mssio` groups use mask zero, so `.set_mux` clears the fabric bit for the selected peripheral.
- There is no pinconf or GPIO support in this driver; consumers expecting electrical pad configuration must use the MSSIO driver.

## Test/Build Signals

- Build signal: compiled when `CONFIG_PINCTRL_POLARFIRE_SOC` is enabled.
- Probe signal: compatible `microchip,mpfs-pinctrl-iomux0` should register a pinctrl device named from `dev_name(dev)`.
- Runtime signal: selecting `_fabric` groups should set bits in `MPFS_IOMUX0_REG`; selecting `_mssio` groups should clear the same bits.
- Debug signal: pinctrl debug output reports device name for each logical pin.
