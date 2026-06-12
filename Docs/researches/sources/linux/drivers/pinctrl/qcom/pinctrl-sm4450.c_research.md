# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sm4450.c

## Purpose
This file is the Qualcomm SM4450 TLMM pin controller driver. It supplies the main SoC pin metadata for the shared `pinctrl-msm` core: 144 pin descriptors, 137 GPIO-capable lines, SDC1/SDC2 special pins, a UFS reset pseudo-pin, QUP I3C mode support, eGPIO fields, and a PDC wake IRQ map.

## Important APIs/data structures
The key object is `sm4450_tlmm`, a `struct msm_pinctrl_soc_data` with pins, functions, groups, `ngpios = 137`, and `sm4450_pdc_map`. Probe passes this descriptor directly to `msm_pinctrl_probe()`.

`PINGROUP()` creates ordinary TLMM GPIO groups with mux, pull, drive, input/output, interrupt fields, and `egpio_enable`/`egpio_present` bit positions. `SDC_QDSD_PINGROUP()` describes SDC-only pins. `UFS_RESET()` describes a UFS reset group. `QUP_I3C()` describes extra mode register fields for QUP I3C functions.

The data set includes `sm4450_pins[]`, generated per-GPIO pin arrays, SDC pin arrays, `ufs_reset_pins[]`, `enum sm4450_functions`, function-to-group arrays, `sm4450_groups[]`, and `sm4450_pdc_map[]`.

## Control flow
`arch_initcall(sm4450_tlmm_init)` registers a platform driver named `sm4450-tlmm`. The OF match table binds `qcom,sm4450-tlmm`. Probe calls `msm_pinctrl_probe(pdev, &sm4450_tlmm)`, and all later mux, config, GPIO, and IRQ operations are handled by the common MSM core.

The module exit path unregisters the platform driver. There is no custom runtime logic beyond static data registration.

## Dependencies
The file depends on Linux module, OF, and platform-device APIs, and on `pinctrl-msm.h`. It assumes the common Qualcomm core supports eGPIO metadata and QUP I3C mode register metadata.

Device-tree integration depends on the `qcom,sm4450-tlmm` compatible string, TLMM register resources, and the PDC interrupt controller numbering in `sm4450_pdc_map`.

## Integration points
SM4450 consumers reference functions for QUP0/QUP1 serial engines, I3C IBI, camera clocks and CCI, MDP vsync, QDSS/CTI, PCIe clock request, UIM, USB, SD write protect, SDC test triggers, navigation, WLAN ADC test, and debug/test functions. GPIO IRQ wake integrates through the PDC map.

The non-GPIO descriptors at the end of the pin list allow pinctrl states for UFS reset and SDC1/SDC2 while `ngpios = 137` limits exported GPIO lines to the TLMM GPIO range.

## Risks
SM4450 mixes ordinary GPIOs, special SDC pins, UFS reset, QUP I3C auxiliary registers, and eGPIO fields. That makes register-offset errors more likely than in a simple TLMM table. Incorrect PDC map entries can break suspend wake for only selected GPIOs, which may be hard to catch in basic boot testing.

Function and group names are part of the device-tree ABI. Renaming or reordering entries without updating bindings and DTS users can break pinctrl state lookup.

## Test/build signals
Build signals include successful compilation of all `PINGROUP()`, `QUP_I3C()`, `UFS_RESET()`, and `SDC_QDSD_PINGROUP()` entries. Runtime signals are successful probe for `qcom,sm4450-tlmm`, correct debugfs group/function listing, working UFS reset and SDC states, QUP I3C operation where used, GPIO IRQ operation, and suspend wake tests for GPIOs listed in `sm4450_pdc_map`.
