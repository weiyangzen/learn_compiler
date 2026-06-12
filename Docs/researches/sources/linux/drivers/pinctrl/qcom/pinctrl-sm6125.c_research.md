# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm6125.c

## Purpose
This file is the Qualcomm SM6125 TLMM pin controller driver. It supplies main SoC pin metadata to `pinctrl-msm` for 141 pin descriptors, 134 GPIO-capable lines, SDC1/SDC2 special pins, UFS reset, south/east/west register tiles, and MPM wake IRQ routing.

## Important APIs/data structures
The main descriptor is `sm6125_tlmm`, a `struct msm_pinctrl_soc_data` containing `sm6125_pins`, `sm6125_functions`, `sm6125_groups`, `ngpios = 134`, `sm6125_tiles`, and `sm6125_mpm_map`.

`sm6125_tiles[]` names the register regions `"south"`, `"east"`, and `"west"`. `PINGROUP()` records the tile id, builds mux arrays, and defines GPIO control and interrupt bit positions. `SDC_QDSD_PINGROUP()` is tile-aware for SDC pins, while `UFS_RESET()` describes the storage reset pin.

The tables include generated per-GPIO pin arrays, SDC/UFS pin arrays, a large `enum sm6125_functions`, function-to-group arrays, a sparse `sm6125_groups[]` table, and `sm6125_mpm_map[]`.

## Control flow
`arch_initcall(sm6125_tlmm_init)` registers the platform driver named `sm6125-tlmm`. OF matching uses compatible `qcom,sm6125-tlmm`. Probe calls `msm_pinctrl_probe(pdev, &sm6125_tlmm)`.

The rest of the driver is declarative. The common MSM pinctrl core performs pinctrl registration, GPIO chip registration, mux switching, pin configuration, and interrupt handling from these tables.

## Dependencies
The file depends on Linux module, OF, and platform-device APIs, plus the shared Qualcomm MSM pinctrl core. The dual SPDX license indicates the source metadata is intended for GPL-2.0-only or BSD-2-Clause reuse, while the module declares GPL v2.

Hardware and DTS dependencies include the three TLMM tile register regions, SDC1 controls in the west tile, SDC2 controls in the south tile, UFS reset offset `0x84000`, and MPM wake hwirq numbering.

## Integration points
Consumers bind through `qcom,sm6125-tlmm`. DTS pinctrl states reference QUP00 through QUP14, camera/CCI, QDSS, UIM, MDP vsync, TGU, WLAN ADC, USB, DisplayPort/eDP hotplug-style functions, audio functions, SoundWire, MI2S, DMIC, and modem/navigation signals.

The common core uses `tiles` and `ntiles` to route register accesses to the correct memory resource. Wake-capable GPIOs integrate through `sm6125_mpm_map`.

## Risks
SM6125 has a large function enum and many similarly named test, audio, and display functions. Name drift can break DTS state lookup even when the C file still builds. Tile mistakes are especially risky because they route otherwise valid GPIO offsets to the wrong register resource.

The MPM wake map must match platform firmware expectations. Incorrect mappings can leave GPIO interrupts working during runtime but fail as wake sources during suspend.

## Test/build signals
Build signals include successful compilation of all macro-generated mux references and tile-aware special pin groups. Runtime signals include probe for `qcom,sm6125-tlmm`, visible groups/functions in pinctrl debugfs, working GPIO lines below 134, correct SDC/UFS states, and suspend wake validation for `sm6125_mpm_map` entries. DTS validation should cover all SM6125 pinctrl state function/group names.
