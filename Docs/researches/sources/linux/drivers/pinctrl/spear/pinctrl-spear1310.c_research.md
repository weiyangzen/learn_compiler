# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear1310.c

## Purpose

This file is the SoC-specific pinctrl/pinmux driver description for ST SPEAr1310. It maps the SPEAr1310 pad space from pins 0 through 245 into Linux pinctrl pin descriptors, functional pin groups, mux register operations, GPIO-capable pin groups, and a platform driver bound by the device-tree compatible string `st,spear1310-pinmux`.

The file is almost entirely declarative. Its main role is to translate board-level pinctrl function requests into writes against SPEAr1310 pad function, pad direction, peripheral, PCIe/SATA, and memory-card interface configuration registers. It does not implement the generic pinctrl operations itself; it passes a filled `struct spear_pinctrl_machdata` to the shared SPEAr pinctrl probe.

## Important APIs/Data Structures

- `spear1310_pins` describes the full pin range with `SPEAR_PIN_0_TO_101` and `SPEAR_PIN_102_TO_245`.
- Register and mask macros describe hardware layout, including `PERIP_CFG`, `PCIE_SATA_CFG`, `PAD_FUNCTION_EN_*`, `PAD_DIRECTION_SEL_*`, and many `PMX_*_MASK` values.
- Every functional block follows the same data shape: a `static const unsigned ..._pins[]`, one or more `struct spear_muxreg` entries, a `struct spear_modemux`, a `struct spear_pingroup`, a group-name array, and a `struct spear_function`.
- Major exposed functions include I2C, SSP, I2S, CLCD, ARM GPIO, SMI, GMII/RGMII/SMII, NAND, keyboard, UARTs, GPT timers, SDHCI/CF/XD, touch, RS485/TDM, CAN, PCI, PCIe, SATA, SSP1, and GPT64.
- `DEFINE_2_MUXREG(...)` and `GPIO_PINGROUP(...)` materialize GPIO mux metadata for many pins and pin groups. The macro calls associate the same pads with both a function-enable register and a direction-select register.
- `spear1310_pingroups` and `spear1310_functions` are the central registration arrays consumed by the generic SPEAr pinctrl driver.
- `spear1310_machdata` binds pin descriptors, groups, functions, GPIO pin groups, and the fact that board mode selection is not supported through `.modes_supported = false`.
- `spear1310_pinctrl_of_match`, `spear1310_pinctrl_probe`, `spear1310_pinctrl_driver`, and `spear1310_pinctrl_init` provide the platform-driver entry points.

## Control Flow

At build/init time, all pin, group, function, mux, and GPIO metadata are statically initialized. `arch_initcall(spear1310_pinctrl_init)` registers `spear1310_pinctrl_driver` early during kernel boot. When a matching platform device with compatible `st,spear1310-pinmux` appears, the driver calls `spear1310_pinctrl_probe`.

The probe is deliberately thin: it forwards `pdev` and `&spear1310_machdata` to `spear_pinctrl_probe`. All later pinctrl operations are expected to be handled by the shared SPEAr implementation using the static tables in this file. Function selection therefore flows from a pinctrl consumer selecting a named function/group, through `spear1310_functions` and `spear1310_pingroups`, into `spear_modemux` and `spear_muxreg` register writes.

## Dependencies

The file includes Linux platform-driver and init headers plus `pinctrl-spear.h`. The visible dependency surface consists of `struct spear_pinctrl_machdata`, `struct spear_pingroup`, `struct spear_function`, `struct spear_muxreg`, `struct spear_modemux`, `struct spear_gpio_pingroup`, `SPEAR_PIN_*`, `DEFINE_2_MUXREG`, `GPIO_PINGROUP`, `ARRAY_SIZE`, `spear_pinctrl_probe`, and the platform-driver APIs.

The report is based only on this listed source file. The behavior of the generic helper functions and macros is inferred from how this file uses them, not from reading their definitions.

## Integration Points

- Device tree binds the driver through `st,spear1310-pinmux`.
- The generic SPEAr pinctrl core receives `spear1310_machdata`.
- Function/group names are the user-visible pinctrl names that board DTS files and peripheral drivers must match, such as `i2c0`, `uart0`, `sdhci`, `pcie`, and `sata`.
- GPIO integration is provided by `spear1310_gpio_pingroup`, giving the shared core enough mux information to switch selected pads between peripheral and GPIO roles.
- Storage and high-speed interfaces are multiplexed through shared hardware registers: NAND, SDHCI/CF/XD, PCIe, and SATA groups have especially important integration with the board's selected peripheral topology.

## Risks

- The file contains dense, manual register/mask tables. A wrong mask, value, register offset, or pin list silently routes pads to the wrong peripheral.
- Several groups intentionally overlap pins because the hardware shares pads across functions. Board pinctrl data must avoid incompatible simultaneous selections.
- PCIe/SATA and MCI-related groups depend on multi-bit configuration fields; mistakes can affect clocks, resets, or device-present bits beyond simple pad routing.
- The function pointer `&i2c3_unction` appears with that exact name in the function table. If this is not intentional and no matching symbol exists, compilation would fail; if matching, the typo-like name is a maintainability risk.
- GPIO support depends on the `DEFINE_2_MUXREG` to `GPIO_PINGROUP` consistency. If a pin appears in GPIO metadata without the matching muxreg macro, GPIO request/release behavior may not correctly restore pad muxing.
- There is no runtime validation in this file for conflicting function requests; conflict handling must come from the generic pinctrl core and board configuration.

## Test/Build Signals

- Compile coverage should include the SPEAr1310 pinctrl object and catch missing symbols in the large static tables, especially the typo-like `i2c3_unction`.
- Device-tree boot testing should confirm a `st,spear1310-pinmux` node probes successfully and the platform driver calls `spear_pinctrl_probe`.
- Pinctrl debugfs or boot logs can validate that all expected groups and functions are registered.
- Functional board tests should exercise representative shared pads: one simple serial/I2C group, one GPIO-capable pad, one storage interface, and one PCIe/SATA selection.
- Because `.modes_supported = false`, tests should not expect the SPEAr mode-selection mechanism used by SPEAr300/320.
