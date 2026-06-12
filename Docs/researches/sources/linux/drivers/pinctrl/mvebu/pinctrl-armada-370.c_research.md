# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-armada-370.c

## Purpose

This file provides the Armada 370 (`mv88f6710`) pinctrl descriptor for the shared MVEBU pinctrl core. It lists MPP modes, GPIO ranges, the OF match table, and a built-in probe wrapper.

## Important APIs/Data Structures

- `mv88f6710_mpp_modes` enumerates the alternate functions available on Armada 370 MPP pins.
- `armada_370_pinctrl_info` is the SoC-info object populated at probe time.
- `armada_370_pinctrl_of_match` matches `marvell,mv88f6710-pinctrl`.
- `mv88f6710_mpp_controls` describes one MMIO MPP control block through `MPP_FUNC_CTRL`.
- `mv88f6710_mpp_gpio_ranges` exposes GPIO mapping in two ranges.
- `armada_370_pinctrl_probe()` attaches the SoC info to platform data and calls the shared probe.

## Control Flow

- The built-in platform driver matches the Armada 370 compatible string.
- Probe sets variant zero, controls, mode table, mode count, GPIO ranges, and GPIO range count.
- The MVEBU common probe performs MMIO mapping, pinctrl registration, and GPIO range integration.

## Dependencies

- Shared MVEBU pinctrl core and helper macros.
- Linux platform-driver and OF APIs.
- Build selection through `CONFIG_PINCTRL_ARMADA_370`, which selects `PINCTRL_MVEBU`.

## Integration Points

- Device trees bind through `marvell,mv88f6710-pinctrl`.
- Board pinctrl states reference function names from `mv88f6710_mpp_modes`.
- GPIO consumers use the ranges defined in `mv88f6710_mpp_gpio_ranges`.
- The common MVEBU MMIO control path programs the hardware.

## Risks

- GPIO range definitions must match the actual MPP-to-GPIO mapping; wrong bases break gpiolib association.
- The mode table is large and table-driven, so alternate-function mistakes are hard to catch at compile time.
- Variant is fixed to zero; derivative parts need explicit handling elsewhere.

## Test/Build Signals

- Build signal: `CONFIG_PINCTRL_ARMADA_370` should compile this file and the shared MVEBU core.
- Probe signal: driver name `armada-370-pinctrl` should bind to `marvell,mv88f6710-pinctrl`.
- Runtime signal: pinctrl debug output should show the Armada 370 MPP functions and GPIO ranges.
