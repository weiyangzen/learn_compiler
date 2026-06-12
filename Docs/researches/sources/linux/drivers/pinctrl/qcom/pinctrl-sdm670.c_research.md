# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sdm670.c

## Purpose

This file implements the Qualcomm SDM670 TLMM pinctrl description. It provides pin descriptors, mux functions, GPIO groups, dummy/reserved groups, UFS reset, SDC groups, PDC wake IRQ routing, and dual-edge wake errata metadata for the shared `msm_pinctrl` core.

## Important APIs and Data Structures

- `NORTH`, `SOUTH`, and `WEST` are base offsets used directly in group register calculations.
- `PINGROUP()` builds normal `struct msm_pingroup` entries with ten mux slots including GPIO and standard TLMM bit positions.
- `PINGROUP_DUMMY()` represents pins that have descriptors but no controllable registers or mux functions.
- `SDC_QDSD_PINGROUP()` describes SDC1, SDC2, and SDC1 RCLK special groups.
- `UFS_RESET()` describes the UFS reset group with output control but no normal mux or interrupt controls.
- `sdm670_pins`, `sdm670_functions`, and `sdm670_groups` are the main static pin, mux, and group tables.
- `sdm670_reserved_gpios` marks dummy or unavailable GPIO numbers so the common core does not expose them as normal GPIOs.
- `sdm670_pdc_map` maps TLMM GPIOs to PDC wake IRQs.
- `sdm670_pinctrl` sets `ngpios = 151`, reserved GPIOs, wake IRQ mappings, and `wakeirq_dual_edge_errata = true`.

## Control Flow

The platform driver is registered from `arch_initcall(sdm670_pinctrl_init)`. It binds Device Tree nodes with `qcom,sdm670-tlmm`. Probe calls `msm_pinctrl_probe(pdev, &sdm670_pinctrl)`, leaving all registration and runtime operations to the common MSM pinctrl core.

## Dependencies

The driver uses Linux module, OF, and platform-device APIs and the shared Qualcomm `pinctrl-msm.h` implementation. It depends on the common core to handle reserved GPIOs, dummy groups with invalid bit positions, PDC wake IRQ mapping, and the dual-edge wake erratum flag.

## Integration Points

- Device Tree compatible: `qcom,sdm670-tlmm`.
- Platform driver name: `sdm670-pinctrl`.
- Board DT pinctrl states reference groups and functions for QUP, MI2S, WSA, TSIF, SDC4, UIM, PCIe, navigation PPS/GPS, QDSS, and other SoC functions.
- Wake integration uses `sdm670_pdc_map`.
- Storage integration uses the UFS reset group and SDC special groups.

## Risks

- Dummy groups and `sdm670_reserved_gpios` must stay synchronized. Exposing dummy pins as real GPIOs would cause invalid register accesses or unusable GPIOs.
- Register bases are encoded as numeric offsets rather than named tiles, so a wrong base value in a group can redirect accesses across TLMM regions.
- `wakeirq_dual_edge_errata = true` changes interrupt wake behavior; removing it could regress dual-edge wake on affected hardware.
- SDC and UFS groups use nonstandard register semantics and need targeted validation.
- The file has many mux slots with placeholders; reordering slots changes the function selector interpretation.

## Test and Build Signals

The driver includes OF module-table metadata, module description/license metadata, and arch init plus module exit paths. Build validation checks table references and macro expansion. Runtime validation includes probe of `qcom,sdm670-tlmm`, confirmation that reserved GPIOs are not exposed, GPIO and interrupt tests on regular pins, dual-edge wake tests using `sdm670_pdc_map`, and storage/audio/display pinctrl state tests for UFS, SDC, QUP, MI2S, WSA, TSIF, and UIM functions.
