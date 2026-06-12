# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8660.c

## Purpose
This file is the Qualcomm MSM8660 TLMM pin controller description. It provides the shared MSM pinctrl core with GPIO, SDC, mux-function, register-offset, and platform-driver data for an older Qualcomm SoC.

## Important APIs and Data Structures
- `msm8660_pins[]` declares 179 pins: GPIO 0-172 plus SDC3 and SDC4 clock, command, and data groups.
- `DECLARE_MSM_GPIO_PIN` creates one-pin GPIO arrays.
- `PINGROUP` defines 8-slot GPIO groups, with control registers at `0x1000 + 0x10 * id` and separate interrupt target registers at `0x400 + 0x4 * id`.
- `SDC_PINGROUP` models non-GPIO SDC3/SDC4 groups with pull/drive bit positions and disabled mux/IRQ fields.
- `enum msm8660_functions`, function group arrays, and `msm8660_functions[]` expose LCDC, DSUB, GSBI, USB FS, TSIF, MI2S/I2S/PCM, EBI2, HDMI, VFE, clocks, SDC, PS_HOLD, and related mux options.
- `msm8660_groups[]` and `msm8660_pinctrl` pass 173 GPIOs plus SDC groups to the common core.

## Control Flow
The driver is registered during `arch_initcall`. OF matching on `qcom,msm8660-pinctrl` calls `msm8660_pinctrl_probe()`, which delegates to `msm_pinctrl_probe()`. Runtime pinctrl, GPIO, interrupt, and PM flows are all implemented by the shared MSM core.

## Dependencies
The file includes module, OF, platform-device headers and `pinctrl-msm.h`. It depends on common-core support for old-style separate interrupt target registers, high-ack interrupt status, and one-bit interrupt detection.

## Integration Points
Device-tree nodes bind through `qcom,msm8660-pinctrl`. Pin users reference groups such as `gpio0`-`gpio172`, `sdc3_*`, and `sdc4_*`, and functions such as `gsbi*`, `lcdc`, `ebi2`, `hdmi`, `mi2s`, `pcm`, and `ps_hold`. The `ps_hold` function name enables common restart/poweroff setup.

## Risks
This SoC uses `intr_detection_width = 1`, so both-edge IRQs require software polarity flipping in the core. Separate interrupt-target registers and `intr_ack_high = 1` must match hardware; otherwise IRQ routing or acknowledge behavior can fail. Many broad buses share large pin ranges, making function/group table mistakes likely to cause visible peripheral conflicts.

## Test and Build Signals
Build signals are successful compilation with all 52 function definitions and 183 groups. Runtime signals are probe on `qcom,msm8660-pinctrl`, GPIO 0-172 registration, working legacy GSBI/EBI2/display/audio mux states, correct SDC3/SDC4 pin configuration, and PS_HOLD restart/poweroff behavior when configured.
