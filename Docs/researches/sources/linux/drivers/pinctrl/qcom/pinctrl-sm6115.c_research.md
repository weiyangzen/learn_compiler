# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm6115.c

## Purpose
This file is the Qualcomm SM6115 main TLMM pin controller driver. It describes 121 pin descriptors, 114 GPIO-capable lines, SDC1/SDC2 special pins, a UFS reset pseudo-pin, tile-aware register layout, and an MPM wake IRQ map for the shared `pinctrl-msm` core.

## Important APIs/data structures
The exported SoC data is `sm6115_tlmm`, a `struct msm_pinctrl_soc_data` with pins, functions, groups, `ngpios = 114`, tile names, and `sm6115_mpm_map`. Probe passes this descriptor to `msm_pinctrl_probe()`.

`sm6115_tiles[]` defines `"south"`, `"east"`, and `"west"` register regions, with enum indexes `SOUTH`, `EAST`, and `WEST`. `PINGROUP()` stores the tile id in each GPIO group and uses 0x1000-spaced group offsets within that tile. `SDC_QDSD_PINGROUP()` describes SDC pins in tile-specific register regions, and `UFS_RESET()` describes the UFS reset line.

The file defines `sm6115_pins[]`, generated per-GPIO pin arrays, SDC and UFS pin arrays, `enum sm6115_functions`, function group arrays, `sm6115_groups[]`, and the `sm6115_mpm_map[]` wake routing table.

## Control flow
The platform driver registers at `arch_initcall(sm6115_tlmm_init)` with driver name `sm6115-tlmm`. OF matching uses `qcom,sm6115-tlmm`. Probe calls `msm_pinctrl_probe(pdev, &sm6115_tlmm)`.

After the common core consumes the SoC descriptor, pinmux, pin configuration, GPIO, and interrupt operations are table-driven. Module exit unregisters the platform driver.

## Dependencies
The file depends on Linux module, OF, and platform-device APIs, and on `pinctrl-msm.h`. It relies on the common MSM core's tile support and MPM wake IRQ mapping support.

Device-tree resources must expose the south/east/west TLMM register tiles in the order expected by `sm6115_tiles[]`. Wake support depends on MPM hwirq numbers matching `sm6115_mpm_map`.

## Integration points
Board DTS files bind through `qcom,sm6115-tlmm` and reference functions for QUP0 through QUP5, camera clocks/CCI, QDSS, UIM, SDC test bus, USB PHY, MDP vsync, audio/test/debug, navigation, WLAN ADC, and modem-related signals. SDC and UFS reset groups are represented as pinctrl groups but not as exported GPIOs.

The tile field in each pingroup integrates with multi-region TLMM resources; incorrect resource ordering would affect every register access for that tile.

## Risks
Tile assignment is the highest-risk structural detail. A correct GPIO number with the wrong tile enum can write to the wrong register window. The MPM wake map is also sensitive because wake failures may only appear during suspend testing.

SM6115 has both this TLMM file and a separate LPASS LPI pinctrl file. DTS authors must use the correct controller for audio LPI pins versus main SoC TLMM pins.

## Test/build signals
Build signals are successful compilation of tile-aware `PINGROUP()` and special pin macros. Runtime signals include successful probe for `qcom,sm6115-tlmm`, correct debugfs group/function listing, working GPIO requests below 114, correct SDC/UFS reset pinctrl states, and suspend wake tests for GPIOs in `sm6115_mpm_map`. Multi-tile register resources should be validated during boot.
