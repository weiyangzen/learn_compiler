# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-rt2880.c

## Purpose

This file supplies the RT2880-specific mux table and platform driver for the mtmips common pinctrl implementation. It defines function groups for I2C, SPI, UART, JTAG, MDIO, SDRAM, and PCI, then registers a platform driver matching RT2880-compatible device-tree nodes.

## Important APIs/Data Structures

- `RT2880_GPIO_MODE_*`: bit positions in the system-controller GPIO mode register.
- `i2c_grp`, `spi_grp`, `uartlite_grp`, `jtag_grp`, `mdio_grp`, `sdram_grp`, `pci_grp`: `mtmips_pmx_func` arrays declared with `FUNC`.
- `rt2880_pinmux_data_act[]`: sentinel-terminated `mtmips_pmx_group` table declared with `GRP`.
- `rt2880_pinctrl_probe()`: passes the SoC mux table to `mtmips_pinctrl_init()`.
- `rt2880_pinctrl_match[]`: OF match table for `"ralink,rt2880-pinctrl"` and `"ralink,rt2880-pinmux"`.

## Control Flow

At core init time, `rt2880_pinctrl_init()` registers the platform driver. On matching device probe, `rt2880_pinctrl_probe()` calls `mtmips_pinctrl_init()` with `rt2880_pinmux_data_act`. The common driver indexes the groups/functions and writes the GPIO mode register when pinctrl states request one of these functions.

## Dependencies

- Linux bitops, module, platform-device, and OF APIs.
- `pinctrl-mtmips.h` for `FUNC`, `GRP`, and `mtmips_pinctrl_init()`.
- The common mtmips driver and Ralink system-controller register access used there.

## Integration Points

- Device tree compatible strings bind this driver to RT2880 pinctrl nodes.
- Group and function names are exposed through the mtmips common pinctrl implementation.
- The mux bit constants must align with RT2880 GPIO mode register layout.

## Risks

- Every group uses mask `1`, so the table assumes single-bit mux controls for all listed RT2880 groups.
- Function pin ranges are contiguous and broad for SDRAM/PCI; accidental GPIO muxing of those pins can disrupt memory or bus operation.
- The compatibility alias `"ralink,rt2880-pinmux"` overlaps with other mtmips drivers, so platform matching must select the intended driver in a given build/DT setup.

## Test/Build Signals

- Build with the mtmips common driver.
- Boot should show the RT2880 platform driver binding and pinctrl registration.
- DTS pin states should test each declared group, especially PCI and SDRAM only on hardware where remuxing is safe.
