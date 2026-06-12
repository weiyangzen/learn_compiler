# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8960.c

## Purpose

This file is the Qualcomm MSM8960 TLMM pin controller description. It is an older-generation table compared with the BLSP-centered MSM891x/MSM89xx files, with many GSBI, HDMI, USB FS, SSBI, audio, camera timer, WLAN/BT/FM, TSIF, and SDC-related mux functions.

It matches device tree compatible `qcom,msm8960-pinctrl` and gives the shared `msm_pinctrl` core the MSM8960-specific pin, function, group, GPIO, and interrupt metadata.

## Important APIs and Data Structures

- `msm8960_pins[]` lists GPIO pin descriptors and special SDC pin descriptors.
- `DECLARE_MSM_GPIO_PINS(pin)` creates one-pin arrays for GPIO groups.
- `PINGROUP(id, f1, ..., f11)` builds GPIO `struct msm_pingroup` entries with GPIO mode and eleven mux alternatives. The larger mux slot count distinguishes this table from several newer files.
- `SDC_PINGROUP(pg_name, ctl, pull, drv)` describes special SDC groups with mux/GPIO/IRQ fields disabled and pull/drive fields enabled.
- `enum msm8960_functions` defines mux IDs such as GSBI instances, HDMI, USB FS, SSBI, TSIF, SDC2/4/5, camera timers, audio interfaces, and wireless coexistence functions.
- `msm8960_functions[]` maps function IDs to function names and group lists.
- `msm8960_groups[]` covers GPIO pingroups 0 through 151 and appends SDC1 and SDC3 special groups.
- `NUM_GPIO_PINGROUPS` is 152, and `msm8960_pinctrl` passes that value as `.ngpios`.

## Control Flow

At `arch_initcall` time, `msm8960_pinctrl_init()` registers the platform driver. The OF match table binds only `qcom,msm8960-pinctrl`. Probe is a one-line wrapper: `msm8960_pinctrl_probe()` calls `msm_pinctrl_probe(pdev, &msm8960_pinctrl)`.

The common Qualcomm pinctrl implementation performs all operational work after probe. This file does not define custom callbacks beyond registration and unregister.

## Dependencies

- Linux module, OF, platform-device, and pinmux headers. This file includes `<linux/pinctrl/pinmux.h>` in addition to the usual module/OF/platform headers.
- `pinctrl-msm.h` for the shared Qualcomm pinctrl structures and probe entry point.
- Device tree compatible `qcom,msm8960-pinctrl`.
- Register layout assumptions specific to MSM8960 GPIO and SDC controls. SDC1 uses control offset `0x20a0`; SDC3 uses `0x20a4`.
- Correct common-core support for wider `.nfuncs = 12` GPIO groups and `NA` placeholders.

## Integration Points

- Board DTS files select mux states with the function and group strings in this file.
- GPIO users see 152 GPIO lines. SDC1 and SDC3 special pads are separate pinconf groups, not GPIO lines.
- The GSBI function groups integrate with serial, SPI, and I2C-style board configurations on this older Qualcomm generation.
- HDMI, USB FS, TSIF, audio, camera, wireless, GPS, SSBI, and SDC-related consumers depend on the mux definitions here.
- GPIO IRQ users rely on each GPIO group's interrupt register offsets and bit positions.

## Risks

- MSM8960 uses eleven non-GPIO mux parameters per `PINGROUP`, unlike several sibling files that use nine. Porting entries between drivers without adapting the macro arity will fail or misrepresent hardware.
- The source uses `NA` rather than `_` as the unavailable mux token. That must align with `enum msm8960_functions` and `msm_mux_NA`.
- SDC special groups only cover SDC1 and SDC3; SDC2/4/5 appear as mux functions on GPIO groups. Treating all SDCs as special pads would be incorrect.
- This older SoC has many sparse or reserved GPIO groups with `NA` muxes. Removing apparently unused entries can shift group order and break GPIO numbering.
- Register offsets are hard-coded in macros and special groups. Wrong offsets compile but produce hardware-only failures.

## Test and Build Signals

- Successful compilation confirms all `msm_mux_*` symbols created by `PINGROUP` are represented in the enum.
- Boot should show `msm8960-pinctrl` binding and registering 152 GPIOs.
- Device-tree state application should be checked for GSBI, HDMI, USB FS, audio, and SDC group/function names because those are common integration points.
- Runtime GPIO IRQ tests should verify interrupt polarity, detection, status, and target fields.
- MMC tests should specifically distinguish special SDC1/SDC3 pull-drive groups from GPIO-muxed SDC2/SDC4/SDC5 functions.
