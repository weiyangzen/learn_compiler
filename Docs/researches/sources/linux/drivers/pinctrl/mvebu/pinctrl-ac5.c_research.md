# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-ac5.c

## Purpose

This file provides the Marvell AC5 SoC pinctrl descriptor for the shared MVEBU pinctrl core. It defines MPP modes, GPIO ranges, OF matching, and a built-in platform driver that feeds AC5 data into `mvebu_pinctrl_simple_mmio_probe()`.

## Important APIs/Data Structures

- `ac5_mpp_modes` lists per-MPP alternate functions for AC5 pins.
- `ac5_pinctrl_info` is the `struct mvebu_pinctrl_soc_info` populated during probe.
- `ac5_pinctrl_of_match` matches `marvell,ac5-pinctrl`.
- `ac5_mpp_controls` describes the MMIO MPP control block using `MPP_FUNC_CTRL(0, 46, NULL, mvebu_mmio_mpp_ctrl)`.
- `ac5_mpp_gpio_ranges` exposes GPIO mapping for pins 0 through 45.
- `ac5_pinctrl_probe()` fills the common SoC-info structure and delegates to the shared core.

## Control Flow

- The built-in platform driver matches an AC5 pinctrl device-tree node.
- Probe sets variant zero, control descriptors, GPIO ranges, mode table, and mode count.
- The populated `mvebu_pinctrl_soc_info` is attached to `pdev->dev.platform_data`.
- `mvebu_pinctrl_simple_mmio_probe()` registers the pinctrl instance using the shared MVEBU implementation.

## Dependencies

- Shared MVEBU pinctrl core declarations and MMIO helpers from the local MVEBU pinctrl implementation.
- Linux platform-driver and OF match infrastructure.
- Build selection through `CONFIG_PINCTRL_AC5`, which selects `PINCTRL_MVEBU`.

## Integration Points

- Device trees bind with compatible `marvell,ac5-pinctrl`.
- GPIO consumers rely on the single GPIO range covering MPP pins 0-45.
- Peripheral pinctrl states use function names in `ac5_mpp_modes`.
- The shared MVEBU core performs actual register access and pinctrl registration.

## Risks

- `soc->nmodes` is derived from `ac5_mpp_controls[0].npins`, so control descriptor pin count must match the mode table.
- The file has no variant handling; any AC5 revision differences require new data or code.
- Mode table errors directly expose wrong alternate functions to pinctrl consumers.

## Test/Build Signals

- Build signal: `CONFIG_PINCTRL_AC5` should compile this file with `pinctrl-mvebu.o`.
- Probe signal: `marvell,ac5-pinctrl` should bind to driver `ac5-pinctrl`.
- Runtime signal: the shared core should enumerate AC5 MPP modes and a GPIO range for pins 0-45.
