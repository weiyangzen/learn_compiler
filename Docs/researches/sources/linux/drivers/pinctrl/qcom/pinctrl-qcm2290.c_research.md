# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-qcm2290.c

## Purpose

This file is the Qualcomm QCM2290 TLMM pinctrl data driver. It describes GPIO pins, eGPIO-capable pins, QUP and peripheral muxes, SDC pads, wake IRQ routing, and SoC-specific register bit positions, then registers the data with the shared Qualcomm MSM pinctrl core.

## Important APIs/Data Structures

- `qcm2290_pins[]` declares 134 pinctrl-visible pins: GPIO 0 through GPIO 126 plus SDC1_RCLK, SDC1_CLK/CMD/DATA, and SDC2_CLK/CMD/DATA.
- `PINGROUP(id, ...)` defines regular GPIO groups with 0x1000-byte register spacing. It uses standard TLMM fields and additionally sets `.egpio_enable = 12` and `.egpio_present = 11`.
- `SDC_QDSD_PINGROUP()` describes the non-GPIO SDC pads with only pull and drive-strength fields.
- `UFS_RESET()` is defined for the common pattern but is not used by the QCM2290 group table in this file.
- `enum qcm2290_functions`, `*_groups[]`, and `qcm2290_functions[]` expose functions such as QUP0-QUP5, QDSS GPIO/CTI, CCI, camera clocks, PBS outputs, PWM, UIM, GCC GP clocks, DDR PXI/BIST, MPM power, navigation/GSM signals, and eGPIO.
- `qcm2290_groups[]` is indexed explicitly. The comment explains that dummy groups preserve group index alignment with pin descriptors while preventing clients from requesting nonexistent groups.
- `qcm2290_mpm_map[]` maps selected GPIOs to MPM wake interrupt IDs.
- `qcm2290_pinctrl` sets `.ngpios = 127`, wake IRQ data, and `.egpio_func = 9`, identifying the mux function slot used for eGPIO.

## Control Flow

`qcm2290_pinctrl_init()` registers the platform driver at `arch_initcall()` time. OF matching on `qcom,qcm2290-tlmm` calls `qcm2290_pinctrl_probe()`, which delegates to `msm_pinctrl_probe(pdev, &qcm2290_pinctrl)`. The common core then registers the pin controller and GPIO controller and uses the static tables for mux, config, IRQ, wake, and eGPIO handling. Module exit unregisters the platform driver.

## Dependencies

The file uses Linux module, OF, and platform device APIs plus the local `pinctrl-msm.h` definitions. It depends on the common Qualcomm MSM pinctrl core for interpreting `egpio_enable`, `egpio_present`, `egpio_func`, wake IRQ maps, and the standard `struct msm_pingroup` register fields.

## Integration Points

- Device trees select the driver with `compatible = "qcom,qcm2290-tlmm"`.
- Consumers use group names like `gpio0`, `sdc1_clk`, and `sdc2_data`, and function names like `qup0`, `qdss_gpio`, `pwm_0`, `uim1_data`, or `egpio`.
- `.ngpios = 127` exposes only GPIO 0 through GPIO 126 through gpiolib; SDC pads are pinctrl-only.
- eGPIO integration depends on both the per-group eGPIO bit fields and `.egpio_func = 9`; several high-numbered GPIO groups have `egpio` in the final mux slot.
- Wake behavior integrates through `qcm2290_mpm_map[]`.

## Risks

- eGPIO behavior is easy to break because it depends on three separate pieces of data: per-group enable/present bits, eGPIO mux slot placement, and the SoC-level `.egpio_func`.
- Explicit array indexes and dummy groups preserve pin/group alignment. Removing dummy entries or reordering groups can shift group IDs relative to pin descriptors.
- SDC pad entries are pinctrl-only and should not be counted as GPIOs.
- The unused `UFS_RESET()` macro may invite accidental assumptions that QCM2290 has a UFS reset group in this table.
- Incorrect wake map entries can cause suspend wake failures without affecting normal GPIO operation.

## Test/Build Signals

- A kernel build should catch missing mux symbols, invalid `struct msm_pingroup` fields, and bad designated initializers.
- Device-tree validation should verify the `qcom,qcm2290-tlmm` compatible and valid group/function names.
- Runtime probe should expose 127 GPIO lines, pinctrl-only SDC groups, and eGPIO muxing for the supported high-numbered GPIOs.
- Hardware tests should cover QUP muxing, camera/CCI pins, PWM/UIM pins, SDC pad configuration, eGPIO mode selection, GPIO IRQs, and wake on mapped GPIOs.
