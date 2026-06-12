# Research: sources/linux/drivers/pinctrl/bcm/pinctrl-bcm4908.c

## Purpose
This file implements the BCM4908 pinmux controller. It exposes 86 pins, declares the SoC's alternate-function groups, and programs mux selections through the BCM4908 test-port command/data registers.

## Important APIs/Data Structures
`struct bcm4908_pinctrl` holds device state, MMIO base, a mutex, the registered `pinctrl_dev`, and a mutable `pinctrl_desc`. `struct bcm4908_pinctrl_pin_setup` pairs each hardware pin number with the function value to write. `struct bcm4908_pinctrl_grp` stores named pin groups and their setup arrays, and `struct bcm4908_pinctrl_function` maps function names to allowed groups. Generic pinctrl and pinmux helpers store groups/functions after probe.

## Control Flow
`bcm4908_pinctrl_probe()` allocates state, maps resource 0, generates `pin0` through `pin85` names, registers pinctrl, adds every static group with `pinctrl_generic_add_group()`, and adds each function with `pinmux_generic_add_function()`. `bcm4908_pinctrl_set_mux()` retrieves the chosen group and, under the controller mutex, writes each pin/function pair to `BLOCK_DATA_MSB`, `BLOCK_DATA_LSB`, and then `COMMAND` with `BCM4908_TEST_PORT_CMD_LOAD_MUX_REG`.

## Dependencies
The driver depends on platform MMIO helpers, Linux pinctrl core generic group/function APIs, pinconf-generic DT map parsing for group nodes, and a mutex to serialize test-port command writes. The hardware programming path depends on the packed LSB register format where pin number and function value share one command payload.

## Integration Points
Device-tree matching uses `brcm,bcm4908-pinctrl`. Pinctrl consumers select named functions such as LED, high-speed UART, I2C, I2S, NAND, eMMC, and USB power groups. The file registers only pinmux behavior; GPIO ownership and electrical configuration are expected to come from other blocks.

## Risks
The test-port interface is command-oriented, so concurrent or partial writes could corrupt mux programming; the mutex is the key protection. The group table contains alternate placements for some functions, and an incorrect pin/function pair would program valid-looking but wrong hardware state. The driver does not provide a mux readback path, so runtime validation depends on hardware behavior or register tracing rather than pinctrl debug state.

## Test/Build Signals
The file declares `module_platform_driver(bcm4908_pinctrl_driver)` and an OF device table. Build coverage should catch generic pinctrl API mismatches. Runtime signals include successful pinctrl registration, populated generic groups/functions, and observed writes to `BCM4908_TEST_PORT_COMMAND` when DT selects a function group.
