# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sdx75.c

## Purpose
This file is the Qualcomm SDX75 TLMM pin controller driver. It provides static pin, function, group, and wake IRQ routing metadata to the shared MSM pinctrl core for a larger modem SoC with 140 pin descriptors, 133 GPIO-capable lines, SDC1/SDC2 special pins, and extensive Ethernet, QUP, QLINK, PCIe, and debug mux options.

## Important APIs/data structures
The central object is `sdx75_pinctrl`, a `struct msm_pinctrl_soc_data` that points at `sdx75_pins`, `sdx75_functions`, `sdx75_groups`, and `sdx75_pdc_map`. Unlike older SDX files, the OF match table stores this pointer in `.data`, and probe retrieves it using `of_device_get_match_data()`.

`PINGROUP()` defines ordinary GPIO groups with 0x1000-byte register spacing, a ten-function mux array plus GPIO mode, normal GPIO control bits, interrupt bits, and SDX75-specific `egpio_enable` and `egpio_present` fields. `SDC_QDSD_PINGROUP()` covers SDC/QDSD-only pins.

The data tables include generated `gpioN_pins[]` arrays, SDC1 and SDC2 pin arrays, `enum sdx75_functions`, many function-to-group arrays, a sparse `sdx75_groups[]` table, and `sdx75_pdc_map[]`.

## Control flow
At `arch_initcall`, the driver registers `sdx75_pinctrl_driver`. The compatible string is `qcom,sdx75-tlmm`; its match entry carries `&sdx75_pinctrl`. Probe validates that match data exists and returns `-EINVAL` if it does not, then calls `msm_pinctrl_probe()` with the matched SoC data.

After probe, all pin configuration, mux selection, GPIO operations, and interrupt handling are performed by the common MSM core against the static register descriptions in this file.

## Dependencies
The file depends on Linux module, OF, and platform-device APIs, plus `pinctrl-msm.h`. It depends on device-tree resources and compatible strings matching SDX75 TLMM, and on the common core understanding `egpio_enable` and `egpio_present` fields.

Hardware dependencies include 0x1000 GPIO register spacing, SDC1 controls at `0x19a000`, SDC2 controls at `0x19b000`, and the PDC numbering encoded in `sdx75_pdc_map`.

## Integration points
Board device trees bind through `qcom,sdx75-tlmm` and reference groups/functions for QUP serial engines, Ethernet MDIO/RGMII/PTP/PPS, PCIe clock requests, QLINK, SPMI, UIM, QDSS/CTI, SDC test-bus signals, audio, navigation, and debug/test functions.

The wake IRQ map connects selected GPIOs to PDC wake sources. `ngpios = 133` restricts the GPIO chip to GPIO 0 through 132, while SDC-only descriptors occupy later pin descriptor indexes.

## Risks
The primary risk is the size and density of the tables. SDX75 has 129 ordinary `PINGROUP()` entries plus seven SDC entries; any mismatch among pin descriptors, generated pin arrays, function enum values, string arrays, and group slots can produce incorrect muxing or failed pinctrl state resolution.

Wake routing is another risk: incorrect `sdx75_pdc_map` entries affect low-power wake behavior. The `egpio_*` bit fields make this driver more sensitive to common-core ABI changes than older SDX drivers.

## Test/build signals
Build signals include successful macro expansion of all `msm_mux_*` references and a valid `of_device_get_match_data()` path. Runtime signals are successful probe for `qcom,sdx75-tlmm`, debugfs visibility of SDX75 functions/groups, GPIO requests below 133, working pinctrl states for SDC1/SDC2 and Ethernet/PCIe functions, and suspend wake tests for PDC-mapped GPIOs.
