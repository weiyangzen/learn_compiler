# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-cygnus-mux.c

## Purpose
This file implements the Broadcom Cygnus IOMUX pinctrl driver. It defines a large table of pins, groups, functions, IOMUX selectors, and GPIO override support for Cygnus SoC peripheral pin routing.

## Important APIs/Data Structures
`struct cygnus_mux` encodes an IOMUX register offset, shift, and alternate value. `struct cygnus_mux_log` tracks which hardware mux fields have already been configured to prevent conflicting double configuration. `struct cygnus_pin_group` and `struct cygnus_pin_function` model pinctrl groups/functions. `struct cygnus_gpio_mux` describes optional GPIO override bits stored as `drv_data` on pin descriptors. `struct cygnus_pinctrl` owns the two MMIO bases, tables, mux log, lock, and registered pinctrl device.

## Control Flow
`cygnus_pinmux_probe()` maps two resources, initializes the mux log for 8 registers times 8 muxes each, copies static pin data into runtime pin descriptors with GPIO override metadata, assigns static groups/functions, and registers pinctrl. `cygnus_pinmux_set_mux()` logs the requested function/group and calls `cygnus_pinmux_set()`, which rejects conflicting writes to an already-configured mux field and otherwise updates the three-bit IOMUX selector. GPIO request/free operations set or clear per-pin override bits in the second register space.

## Dependencies
The driver depends on platform MMIO resources, Linux pinctrl/pinmux core, generic group DT map parsing, and spinlocks for register writes. It uses `arch_initcall()` rather than the ordinary module platform-driver macro, so it is intended to register early.

## Integration Points
The OF compatible is `brcm,cygnus-pinmux`. Pinctrl consumers select named groups for buses such as BSC/I2C, PCIe clock request, I2S, PWM, keypad, SDIO, smart card, SPI, UART, QSPI, NAND, camera, SRAM, USB over-current, and GPIO override-capable pins. GPIO consumers can request pins only when the descriptor's `cygnus_gpio_mux` says override is supported.

## Risks
The mux log intentionally rejects different functions for the same mux field, so DT configurations that rely on reprogramming a field will fail. Some pin groups share pins or mux fields, making table correctness central. GPIO disable currently logs with `dev_err()`, which can produce alarming messages on normal free paths. The code assumes pin numbers can index descriptor `drv_data`, so static pin ordering must match registration expectations.

## Test/Build Signals
The driver registers at `arch_initcall(cygnus_pinmux_init)`. Build signals include pinctrl operation compatibility and successful static table initialization. Runtime signals include mapping both MMIO resources, successful mux-log allocation, clean probe for `brcm,cygnus-pinmux`, conflict rejection for incompatible duplicate mux requests, and GPIO override success/failure according to per-pin support.
