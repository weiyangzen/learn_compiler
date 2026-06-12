# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm6350.c

## Purpose
This file is the Qualcomm SM6350 TLMM pin controller driver. It describes the main SoC pinctrl layout for `pinctrl-msm`, including 164 pin descriptors, 157 GPIO-capable lines, SDC1/SDC2 special pins, UFS reset, a large PDC wake map, and a dual-edge wake IRQ erratum flag.

## Important APIs/data structures
The central descriptor is `sm6350_tlmm`, a `struct msm_pinctrl_soc_data` containing `sm6350_pins`, `sm6350_functions`, `sm6350_groups`, `ngpios = 157`, `sm6350_pdc_map`, and `wakeirq_dual_edge_errata = true`.

`PINGROUP()` defines ordinary GPIO groups with 0x1000-byte register spacing, GPIO control bits, and IRQ control bits. `SDC_PINGROUP()` covers SDC-only pins without GPIO mux or IRQ support. `UFS_RESET()` models the UFS reset line at a fixed offset.

The static data includes generated `gpioN_pins[]`, SDC/UFS pin arrays, `enum sm6350_functions`, function group arrays for camera, CCI, QUP, QDSS, RFFE, audio, display, WLAN, UIM, QLINK, PCIe, USB, and test/debug functions, the sparse `sm6350_groups[]`, and `sm6350_pdc_map[]`.

## Control flow
`arch_initcall(sm6350_tlmm_init)` registers a platform driver named `sm6350-tlmm`. The OF match table uses `qcom,sm6350-tlmm`. Probe passes `&sm6350_tlmm` to `msm_pinctrl_probe()`.

The common MSM core handles all later pinctrl, GPIO, and IRQ operations. Module exit unregisters the driver.

## Dependencies
The file depends on Linux module, OF, platform-device APIs, and `pinctrl-msm.h`. It assumes the common core handles the `wakeirq_dual_edge_errata` flag when configuring wake-capable interrupts.

Device-tree resources must match the SM6350 TLMM register layout. Wake routing depends on PDC interrupt numbers in `sm6350_pdc_map`. SDC controls are at fixed offsets including `0x9f000`/`0xa0000` for SDC1-style pins and `0xa2000` for SDC2 pins as encoded in the group table.

## Integration points
DTS files bind through `qcom,sm6350-tlmm`. Consumers reference groups/functions for QUP serial engines, I3C, CCI/camera MCLKs, QDSS and per-GPIO QDSS tracing, MDP vsync, DisplayPort/eDP, RFFE buses, UIM, QLINK, PCIe clock, USB PHY, audio/LPASS, MI2S, WLAN ADC, TGU, and debug/test functions.

PDC wake integration uses 87 map entries, and the dual-edge erratum flag changes how the common core should program wake interrupts for affected hardware.

## Risks
The dual-edge wake erratum makes interrupt behavior riskier than a normal PDC map; regression testing must include both rising/falling and dual-edge wake cases. The table is also large and sparse, so pin descriptor indexes, group indexes, SDC/UFS pseudo-pins, and `ngpios = 157` must be kept aligned.

SM6350 has many similarly named QDSS, RFFE, camera, and audio functions. A small string or enum mismatch can break device-tree pinctrl states without obvious compile-time coverage if the stale name only exists in DTS.

## Test/build signals
Build signals include successful compilation against `pinctrl-msm.h` and valid macro expansion for all function names. Runtime signals include successful probe for `qcom,sm6350-tlmm`, correct debugfs group/function enumeration, working GPIO requests below 157, validated SDC/UFS states, PDC wake testing for mapped GPIOs, and explicit dual-edge wake testing because `wakeirq_dual_edge_errata` is enabled.
