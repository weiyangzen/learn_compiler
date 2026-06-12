# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-sdm660.c

## Purpose

This file is the TLMM pinctrl driver for Qualcomm SDM660-family platforms, including the compatible fallback for SDM630. It describes the pin descriptors, mux functions, tile layout, GPIO groups, SDC special groups, and MPM wake IRQ mappings for the shared MSM pinctrl core.

## Important APIs and Data Structures

- `sdm660_tiles` names the TLMM tiles `north`, `center`, and `south`.
- `PINGROUP()` builds normal `struct msm_pingroup` entries with a 0x1000 per-GPIO stride, tile assignment, ten mux slots including GPIO, and standard TLMM bit positions for mux, pull, drive, output, input, and interrupts.
- `SDC_QDSD_PINGROUP()` defines SDC1, SDC2, and SDC1 RCLK groups with pull/drive controls and no GPIO interrupt capability.
- `sdm660_pins` declares GPIO descriptors and special SDC descriptors.
- `enum sdm660_functions` and `sdm660_functions` expose a large mux catalog including BLSP, QSPI, MI2S, QDSS, phase flags, navigation/GPS, UIM, WLAN ADC, and test functions.
- `sdm660_groups` binds GPIO groups and special SDC groups to mux functions and register metadata.
- `sdm660_mpm_map` maps GPIOs to MPM wake interrupt numbers.
- `sdm660_pinctrl` is the `struct msm_pinctrl_soc_data` with 114 GPIOs, tile metadata, function/group arrays, and wake IRQ mappings.

## Control Flow

`arch_initcall(sdm660_pinctrl_init)` registers the platform driver during early driver initialization. Device Tree matching accepts `qcom,sdm660-pinctrl` and `qcom,sdm630-pinctrl`. Probe calls `msm_pinctrl_probe(pdev, &sdm660_pinctrl)`, after which the common MSM pinctrl core handles pinctrl, GPIO, and interrupt registration.

## Dependencies

The file depends on Linux module, OF, and platform-device APIs and on the shared `pinctrl-msm.h` definitions. It assumes the MSM pinctrl core knows how to interpret tile names, `struct msm_pingroup` register offsets, special SDC groups, and the wake IRQ map.

## Integration Points

- Device Tree compatibles: `qcom,sdm660-pinctrl` and `qcom,sdm630-pinctrl`.
- Platform driver name: `sdm660-pinctrl`.
- Tile names must match DT memory resource names if multiple TLMM register resources are provided.
- Wake support integrates through `sdm660_mpm_map`, which uses MPM rather than PDC naming.
- BLSP, QSPI, SD card, audio, display sync, UIM, and debug consumers reference the function and group names through DT pinctrl states.

## Risks

- The same table supports SDM660 and SDM630 compatibles, so SoC differences not captured in this shared description can cause board-specific pinmux errors.
- The tile field is part of every normal group; wrong tile assignments can make otherwise valid offsets access the wrong register window.
- SDC groups are appended after GPIO groups and are not part of the `ngpios = 114` GPIO range; ordering mistakes can affect special pin lookup.
- Wake IRQ mappings are hardware-specific and can fail only in low-power wake scenarios.
- The file has many placeholder mux slots; changing slot order affects DT-visible mux values through the common core.

## Test and Build Signals

The driver provides OF device-table metadata, module description/license metadata, and arch init plus module exit registration. Build validation checks the generated pin/function/group references. Runtime signals include probe on either SDM660 or SDM630 compatibles, enumeration of 114 GPIOs plus SDC groups, GPIO interrupt tests, MPM wake tests, and pinctrl state validation for BLSP, QSPI, SD card, UIM, and audio functions.
