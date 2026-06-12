# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sar2130p.c

## Purpose

`pinctrl-sar2130p.c` is the Qualcomm SAR2130P TLMM SoC data driver for the common `pinctrl-msm` implementation. It declares pins, mux functions, groups, SDC special groups, PDC wake interrupt routing, and the platform driver that binds the data to device tree.

## Important APIs/Data Structures

- `REG_SIZE = 0x1000` sets the GPIO register stride with no additional base offset in the group macro.
- `PINGROUP()` defines ten-function GPIO groups: GPIO plus nine alternate mux functions. It also encodes TLMM bit positions and uses `intr_target_kpss_val = 4`.
- `SDC_QDSD_PINGROUP()` defines SDC pad groups with only pull/drive fields.
- `sar2130p_pins[]` lists GPIO pins and SDC pins.
- `sar2130p_functions[]` exposes a large mux catalog including QUP, IBI I3C, QDSS, phase flags, camera/audio, test/debug, QSPI, and timing functions.
- `sar2130p_groups[]` maps each group to its allowed mux alternatives and register offsets.
- `sar2130p_pdc_map[]` maps many GPIOs to PDC wake IRQ numbers.
- `sar2130p_tlmm` sets `ngpios = 156` and supplies the wakeirq map.

## Control Flow

The platform driver is registered during `arch_initcall()`. Device-tree compatible `qcom,sar2130p-tlmm` binds the driver and calls `sar2130p_tlmm_probe()`, which delegates to `msm_pinctrl_probe(pdev, &sar2130p_tlmm)`. The shared Qualcomm core then handles pinctrl, GPIO, irqchip, and wakeirq registration using the static tables.

## Dependencies

- Linux module, OF, and platform-device APIs.
- `pinctrl-msm.h` and its shared Qualcomm TLMM implementation.
- Device-tree compatible string `qcom,sar2130p-tlmm`.
- Correct SAR2130P TLMM register and PDC wake interrupt numbering.

## Integration Points

- Device-tree pinctrl states refer to the function and group strings declared here.
- `msm_pinctrl_probe()` integrates the static SoC data with Linux pinctrl, gpiolib, and interrupt handling.
- `sar2130p_pdc_map[]` connects selected TLMM GPIO interrupts to wake-capable PDC IRQs.
- SDC special groups provide storage pad configuration outside the normal GPIO range.
- The OF match entry includes `.data = &sar2130p_tlmm`, although probe currently passes the same static data directly rather than retrieving match data.

## Risks

- The group and mux tables are large and manually ordered; enum/function/group mismatches can compile cleanly but misconfigure hardware.
- `ngpios = 156` excludes SDC special groups at indexes 156 through 159; off-by-one edits could expose non-GPIO pads as GPIOs.
- Wakeirq mapping correctness is hard to validate without suspend/resume hardware testing.
- The match-table `.data` pointer is redundant with the direct probe argument. Future refactors using generic match-data lookup must keep the behavior equivalent.

## Test/Build Signals

- Build signal is successful compilation of the SAR2130P TLMM driver.
- Runtime checks include probe from `qcom,sar2130p-tlmm`, debugfs exposure of declared functions and groups, GPIO operation for the 156 normal GPIOs, correct SDC pin configuration, and wake tests for GPIOs listed in `sar2130p_pdc_map[]`.
- Static review should verify that SDC pins remain special-only and that `intr_target_kpss_val = 4` matches the target SoC interrupt routing.
