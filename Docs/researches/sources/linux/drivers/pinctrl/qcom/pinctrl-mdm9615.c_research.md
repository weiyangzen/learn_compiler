# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-mdm9615.c

## Purpose
This file describes the Qualcomm MDM9615 TLMM controller for the shared MSM pinctrl core. It maps 88 GPIO pins to a small set of board-relevant mux functions and register layouts, including older interrupt-target register placement.

## Important APIs and Data Structures
- `mdm9615_pins[]` declares GPIO pins 0-87.
- `DECLARE_MSM_GPIO_PINS` creates one-pin arrays for each GPIO group.
- `PINGROUP(id, ...)` creates `struct msm_pingroup` entries with 12 function slots, control registers at `0x1000 + 0x10 * id`, and separate interrupt target registers at `0x400 + 0x4 * id`.
- `enum mdm9615_functions` defines mux IDs for GPIO, GSBI, SDC2, EBI2 LCDC, PS_HOLD, primary/secondary audio, CDC MCLK, and `NA`.
- `mdm9615_functions[]`, `mdm9615_groups[]`, and `mdm9615_pinctrl` provide the data passed to `msm_pinctrl_probe()`. `NUM_GPIO_PINGROUPS` is 88.

## Control Flow
The module registers a platform driver at `arch_initcall`. OF matching accepts `qcom,mdm9615-pinctrl`; the probe wrapper calls `msm_pinctrl_probe(pdev, &mdm9615_pinctrl)`. All pinctrl operations, pinconf operations, GPIO operations, interrupt setup, and PS_HOLD handling are delegated to `pinctrl-msm.c`.

## Dependencies
This file includes module, OF, platform-device, and pinmux headers plus `pinctrl-msm.h`. It depends on the common MSM core understanding `.intr_target_reg`, `.intr_ack_high`, one-bit interrupt detection, and the `ps_hold` mux function name used by restart/poweroff setup.

## Integration Points
Device-tree nodes bind through `qcom,mdm9615-pinctrl`. The table exposes groups named `gpio0` through `gpio87` and function names such as `gsbi2_i2c`, `gsbi3`, `sdc2`, `ebi2_lcdc`, `ps_hold`, `prim_audio`, and `sec_audio`. The presence of `ps_hold` lets the common core register restart and poweroff handling when this controller probes.

## Risks
This older layout uses a separate interrupt target register and `intr_detection_width = 1`, so both-edge IRQs rely on the common driver's software dual-edge workaround. Most groups are filled with `NA`; incorrect assumptions in device tree about unavailable alternate functions will fail or select no meaningful mux. The `ps_hold` name has behavioral meaning in the common core and should not be renamed casually.

## Test and Build Signals
Build signals are successful compilation with the MSM pinctrl core and no missing `MSM_PIN_FUNCTION` group arrays. Runtime signals are platform-driver binding to `qcom,mdm9615-pinctrl`, GPIO 0-87 registration, usable GSBI/audio/SDC2 mux groups, and restart/poweroff setup when the `ps_hold` function is present.
