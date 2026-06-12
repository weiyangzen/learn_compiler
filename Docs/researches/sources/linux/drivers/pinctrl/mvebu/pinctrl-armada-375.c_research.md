# Research: sources/linux/drivers/pinctrl/mvebu/pinctrl-armada-375.c

## Purpose

This file provides the Armada 375 (`mv88f6720`) pinctrl descriptor for the shared MVEBU pinctrl core. It contains MPP function tables, GPIO ranges, OF matching, and a built-in platform driver wrapper.

## Important APIs/Data Structures

- `mv88f6720_mpp_modes` enumerates Armada 375 MPP alternate functions.
- `armada_375_pinctrl_info` is populated by probe and passed to the common core.
- `armada_375_pinctrl_of_match` matches `marvell,mv88f6720-pinctrl`.
- `mv88f6720_mpp_controls` describes the MMIO control block.
- `mv88f6720_mpp_gpio_ranges` exposes GPIO ranges for MPP pins.
- `armada_375_pinctrl_probe()` fills `struct mvebu_pinctrl_soc_info` and calls `mvebu_pinctrl_simple_mmio_probe()`.

## Control Flow

- Platform-driver matching selects this driver for the Armada 375 compatible.
- Probe sets variant zero, control table, mode table, GPIO ranges, and their counts.
- The SoC info is stored in platform data before entering the shared MVEBU simple MMIO probe.
- The shared core handles pinctrl registration and hardware programming.

## Dependencies

- Shared MVEBU pinctrl core declarations and MMIO control callbacks.
- Linux OF and platform-driver support.
- Build selection through `CONFIG_PINCTRL_ARMADA_375`, which selects `PINCTRL_MVEBU`.

## Integration Points

- Device-tree nodes use `marvell,mv88f6720-pinctrl`.
- Peripheral drivers consume MPP function/group names through pinctrl states.
- GPIO ranges connect MPP pins to gpiolib numbering.
- The common core owns the actual pinmux operations.

## Risks

- The table is the source of truth for alternate functions; incorrect entries misroute peripherals.
- `of_match_ptr()` is used in the driver structure, so OF configuration must be present for DT binding.
- The driver has no variant logic; any SoC revision differences require data changes.

## Test/Build Signals

- Build signal: `CONFIG_PINCTRL_ARMADA_375` should build this file with the shared core.
- Probe signal: driver `armada-375-pinctrl` should bind to `marvell,mv88f6720-pinctrl`.
- Runtime signal: pinctrl debug and GPIO range registration should reflect the Armada 375 MPP table.
