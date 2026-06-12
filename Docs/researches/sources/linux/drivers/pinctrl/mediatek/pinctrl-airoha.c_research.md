# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-airoha.c

## Purpose
This file implements the Airoha EN7581/AN7583 pinctrl, GPIO, IRQ, mux, and pinconf driver. It combines large SoC-specific pin/group/function/config tables with local regmap-based callbacks for muxing, GPIO data/direction, interrupt type handling, pull configuration, drive strength, and open-drain control.

## Important APIs/Data Structures
- `struct airoha_pinctrl`: runtime controller with pinctrl device/descriptor, group/function/config tables, chip SCU regmap, GPIO regmap, and embedded GPIO chip state.
- `struct airoha_pinctrl_func_group` and `struct airoha_pinctrl_func`: map named pin groups to one or more register updates, including normal mux and PWM mux paths.
- `struct airoha_pinctrl_conf` and `confs_info`: per-pin register/mask descriptors for pull-up, pull-down, drive E2/E4, and PCIe reset open-drain.
- `airoha_pinctrl_probe()`: allocates state, acquires regmaps, registers pinctrl, adds groups/functions, enables pinctrl, and registers GPIO/IRQ support.
- `airoha_pmxops`, `airoha_confops`, and `airoha_pctlops`: pinmux, pinconf, and pinctrl callback tables.

## Control Flow
Probe selects match data for `airoha,en7581-pinctrl` or `airoha,an7583-pinctrl`, gets the parent regmap and chip SCU syscon regmap, initializes a pinctrl descriptor, registers groups and functions with the generic helpers, enables pinctrl, then adds a GPIO chip. Mux selection finds the selected function/group pair and applies each register update to either the chip SCU regmap or GPIO regmap. GPIO callbacks read/write banked data registers and direction callbacks program output-enable and direction bits. IRQ handling scans status banks, dispatches mapped GPIO IRQs, and acknowledges by writing status bits. Pinconf get/set maps generic bias, drive strength, open-drain, direction, and level requests to per-pin config registers.

## Dependencies
The driver depends on OF match data, platform devices, generic pinctrl/pinmux/pinconf helpers, gpiolib and GPIO IRQ chip infrastructure, regmap MMIO/syscon access, IRQ domain helpers, and MediaTek pinconf constants from `dt-bindings/pinctrl/mt65xx.h`.

## Integration Points
Device-tree compatible strings select EN7581 or AN7583 data. The driver uses the parent node's regmap for GPIO-side registers and the `airoha,en7581-chip-scu` syscon for mux/config registers. It exposes pinctrl states, GPIO lines, and GPIO IRQs to consumers from one platform device.

## Risks
The file carries dense hardware tables, so pin number mismatches, register masks, or function/group names can break muxing without obvious compile failures. GPIO IRQ type programming stores type separately and applies it on unmask, so uninitialized or unsupported types can leave lines disabled. `airoha_pinconf_get()` treats any pull-up or pull-down as an error when querying bias-disable, so the bias logic should be tested carefully. The probe requires both parent regmap and chip SCU syscon; missing firmware nodes fail binding.

## Test/Build Signals
Build with `CONFIG_PINCTRL_AIROHA` and dependencies should compile the driver as built-in or module. Runtime tests should cover both compatibles, group/function mux selection, GPIO input/output, IRQ rising/falling/both/level modes, pinconf pull-up/down/disable, drive strengths 2/4/6/8 mA, PCIe reset open-drain, and failure behavior when syscon or IRQ resources are absent.
