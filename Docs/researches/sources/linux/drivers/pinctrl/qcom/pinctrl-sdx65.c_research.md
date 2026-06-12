# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sdx65.c

## Purpose
This file is the Qualcomm SDX65 TLMM pin controller driver. It describes SDX65 pin metadata for the common `pinctrl-msm` core, including 113 pin descriptors, 109 GPIO-capable lines, SDC1 pins, a UFS reset pseudo-pin, and a PDC wake IRQ map.

## Important APIs/data structures
The exported SoC descriptor is `sdx65_pinctrl`, a `struct msm_pinctrl_soc_data` containing pin descriptors, function descriptors, pin groups, `ngpios = 109`, `wakeirq_map = sdx65_pdc_map`, and `nwakeirq_map`.

`PINGROUP()` maps each GPIO group onto a 0x1000-byte TLMM register block and supplies mux, pull, drive, output-enable, input/output, and interrupt bit locations. `SDC_QDSD_PINGROUP()` models SDC/QDSD pins that have pull and drive fields but no GPIO mux or interrupt path. `UFS_RESET()` models the UFS reset line as a non-GPIO pin group with output-enable and output-value bits at a fixed offset.

The file defines `sdx65_pins[]`, generated `gpioN_pins[]`, SDC pin arrays, `ufs_reset_pins[]`, `enum sdx65_functions`, function group string arrays, `sdx65_groups[]`, and the `sdx65_pdc_map[]` GPIO-to-PDC wake mapping.

## Control flow
`arch_initcall(sdx65_pinctrl_init)` registers a platform driver named `sdx65-tlmm`. The OF match table binds compatible `qcom,sdx65-tlmm`. Probe calls `msm_pinctrl_probe(pdev, &sdx65_pinctrl)`, after which the common Qualcomm core registers pinctrl, pinmux, GPIO, and interrupt support.

There is no per-pin executable logic in this file beyond platform-driver registration and unregistration. All requested pin changes flow through the common core and use the static offsets and bit positions in `sdx65_groups[]`.

## Dependencies
The driver depends on the Linux module, OF, and platform-device APIs, and on the `pinctrl-msm` core for interpreting all tables. The wake mapping depends on the Qualcomm PDC interrupt controller numbering used by SDX65 device trees.

Hardware dependencies include 0x1000-spaced TLMM GPIO blocks, SDC1 registers at `0x9a000`, and UFS reset register offset `0x0` in the TLMM resource.

## Integration points
Device trees integrate through `qcom,sdx65-tlmm`. Consumers use named groups/functions for BLSP, UIM, QDSS, QLINK, SPMI, PCIe, audio, debug, test, SDC1, and UFS reset muxing. GPIO IRQ wake uses `sdx65_pdc_map`, which maps selected GPIO numbers to PDC hwirq numbers.

The non-GPIO pin descriptors allow pinctrl states for SDC and UFS reset while `ngpios = 109` keeps the GPIO chip range limited to real GPIOs.

## Risks
The PDC map is a high-risk table because wrong GPIO-to-PDC pairs break suspend wakeups without necessarily affecting normal GPIO interrupts. The UFS reset pseudo-pin is also sensitive: its output and enable bits differ from ordinary GPIO groups, so incorrect offsets can hold storage reset incorrectly.

The file relies on function enum names matching generated `msm_mux_*` references from `PINGROUP()` entries. Any removed enum value or group string can become either a build error or a runtime pinctrl lookup failure.

## Test/build signals
Build signals are successful compilation with `pinctrl-msm.h` and no missing `msm_mux_*` symbols from macro expansion. Runtime signals include probe of `qcom,sdx65-tlmm`, correct listing of GPIO and SDC/UFS groups, working GPIO interrupts, and successful suspend/resume wake testing for GPIOs listed in `sdx65_pdc_map`. Storage bring-up should verify the UFS reset group.
