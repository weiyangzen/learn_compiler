# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sa8775p.c

## Purpose

`pinctrl-sa8775p.c` describes the Qualcomm SA8775P TLMM block for the common `pinctrl-msm` driver. It provides SoC-specific pin descriptors, mux functions, per-group register layout, UFS/SDC special groups, wake interrupt mappings, and eGPIO metadata.

## Important APIs/Data Structures

- `REG_BASE = 0x100000` and `REG_SIZE = 0x1000` define GPIO register offsets.
- `PINGROUP()` creates ten-function GPIO groups and includes standard TLMM bit positions plus eGPIO presence/enable bits and a four-bit interrupt target field.
- `SDC_QDSD_PINGROUP()` models SDC pads with pull and drive fields and no GPIO/IRQ behavior.
- `UFS_RESET()` models the UFS reset output group.
- `QUP_I3C()` and `QUP_I3C_*_MODE_OFFSET` constants are defined for possible I3C mode-offset metadata, but the final SoC data in this file does not publish a QUP register table.
- `sa8775p_pins[]`, `sa8775p_functions[]`, and `sa8775p_groups[]` are the main static TLMM description arrays.
- `sa8775p_pdc_map[]` maps TLMM GPIOs to PDC wake IRQs.
- `sa8775p_pinctrl` sets `ngpios = 150`, provides the wakeirq map, and sets `egpio_func = 9`.

## Control Flow

At `arch_initcall()` time the file registers `sa8775p_pinctrl_driver`. The OF match table binds `qcom,sa8775p-tlmm` and invokes `sa8775p_pinctrl_probe()`. Probe is a thin wrapper around `msm_pinctrl_probe(pdev, &sa8775p_pinctrl)`, after which the shared core registers the Linux pin controller, GPIO chip, IRQ handling, wake mappings, and pin configuration operations.

## Dependencies

- Linux module, OF, and platform-device APIs.
- Qualcomm `pinctrl-msm` common code and structure definitions.
- Device-tree compatible `qcom,sa8775p-tlmm`.
- Correct SA8775P TLMM hardware register map, including eGPIO and PDC wake interrupt numbering.

## Integration Points

- Board and SoC device trees consume the exposed group/function names for pinctrl states.
- PDC wake integration depends on `sa8775p_pdc_map[]`.
- eGPIO mode is integrated through `egpio_func = 9`, matching the last mux slot in this file's ten-function `PINGROUP()`.
- Storage drivers rely on the UFS reset and SDC special groups for non-GPIO pad configuration.
- Ethernet, display, camera, QUP, I3C in-band interrupt, QDSS, audio, and test/debug muxes are exposed to their respective device-tree consumers through the function tables.

## Risks

- The eGPIO function index is fragile because it must match the generated mux slot order for all groups that include `egpio`.
- SA8775P has a large wakeirq map; incorrect GPIO/PDC pairs can cause wake failures that only appear in suspend tests.
- The file defines QUP I3C helper constants without integrating them into SoC data, so future I3C edits must verify whether common-core support expects an explicit table.
- SDC/UFS special groups do not support ordinary GPIO or interrupt fields; accidental use as normal GPIO groups would be incorrect.

## Test/Build Signals

- Compile the Qualcomm SA8775P pinctrl driver and check for static table initializer warnings.
- Runtime signals include successful probe from a `qcom,sa8775p-tlmm` node, debugfs group/function exposure, working GPIO operations for GPIOs below 150, correct pinctrl state application for board peripherals, and suspend/resume wake tests for mapped PDC GPIOs.
- Table review should check `ARRAY_SIZE()` usage, `ngpios = 150`, special groups after GPIO 148, and eGPIO slot consistency.
