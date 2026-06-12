# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8x74.c

## Purpose

This file is the Qualcomm MSM8x74/MSM8974 TLMM pinctrl data driver. It describes the GPIO, SD-card, and HSIC pins for the SoC family, maps alternate functions to groups, provides legacy register offsets and bit positions, and registers the resulting `msm_pinctrl_soc_data` with the common Qualcomm MSM pinctrl core.

## Important APIs/Data Structures

- `msm8x74_pins[]` declares 154 pinctrl-visible pins: GPIO 0 through GPIO 145, SDC1/SDC2 pads, and HSIC_STROBE/HSIC_DATA.
- `DECLARE_MSM_GPIO_PINS()` creates one single-pin group array per GPIO line.
- `PINGROUP(id, ...)` builds regular GPIO groups. This older driver uses register offsets starting at `0x1000 + 0x10 * id`, with `io_reg = 0x4 + 0x10 * id`, interrupt config/status offsets at `0x8` and `0xc`, mux bit 2, pull bit 0, drive bit 6, output enable bit 9, and interrupt target value 4.
- `SDC_PINGROUP()` defines SDC-only pads at compact control offsets, while `HSIC_PINGROUP()` defines HSIC pads with a smaller set of control bits.
- `enum msm8x74_functions`, `*_groups[]`, and `msm8x74_functions[]` define mux options for BLSP, CCI, UIM, SDC, GP clocks, MI2S, HDMI/eDP, camera clocks, TSIF, HSIC, GRFC, Bluetooth/FM/WLAN, and Slimbus.
- `msm8x74_groups[]` lists GPIO groups 0 through 145 followed by SDC and HSIC special groups.
- `NUM_GPIO_PINGROUPS` is 146, separating actual GPIO lines from special pinctrl-only pads.
- `msm8x74_mpm_map[]` provides GPIO-to-MPM wake IRQ mappings.

## Control Flow

The driver is registered from `msm8x74_pinctrl_init()` through `arch_initcall()`. A matching OF node with `qcom,msm8974-pinctrl` triggers `msm8x74_pinctrl_probe()`, which immediately delegates to `msm_pinctrl_probe(pdev, &msm8x74_pinctrl)`. The common core performs all later pinctrl, GPIO, and IRQ operations based on this static data. `module_exit()` unregisters the platform driver.

## Dependencies

The source uses the Linux module, OF, and platform driver APIs plus `pinctrl-msm.h`. It relies on the common MSM pinctrl implementation to interpret `struct msm_pingroup` fields, expose pin groups/functions to pinctrl, register the GPIO controller, and use `struct msm_gpio_wakeirq_map` for wake routing.

## Integration Points

- Device trees bind through `compatible = "qcom,msm8974-pinctrl"`, not the file name.
- Board pinctrl states reference group names such as `gpio0`, `sdc1_clk`, `hsic_strobe`, and function names such as `blsp_spi1`, `cci_i2c0`, `hdmi_ddc`, or `wlan`.
- `.ngpios = NUM_GPIO_PINGROUPS` exposes GPIO 0 through GPIO 145 to gpiolib; SDC and HSIC pads remain pinctrl-only groups.
- HSIC integration is distinct from normal GPIO and SDC handling through `HSIC_PINGROUP()` and the `hsic_ctl` function group.
- Wake integration depends on `msm8x74_mpm_map[]`, including mappings for GPIO 102 and GPIO 144 in addition to common low-numbered GPIOs.

## Risks

- This driver uses a different register stride and base formula than newer TLMM files. Copying newer 0x1000-spaced assumptions into this file would corrupt register addressing.
- The HSIC and SDC groups intentionally disable most GPIO and interrupt fields. Treating them as normal GPIO groups would expose unsupported operations.
- `NUM_GPIO_PINGROUPS` must remain aligned with the last real GPIO group, not the full pin descriptor count.
- Device-tree compatibility is `qcom,msm8974-pinctrl`; changing it would break existing boards using the MSM8x74 family.
- Alternate functions such as BLSP chip-select variants and GRFC groups are sparse and pin-specific, making mux slot order sensitive.

## Test/Build Signals

- Compile coverage should catch missing enum/function symbols and structural mismatches with `pinctrl-msm.h`.
- Device-tree checks should verify the MSM8974 compatible and valid group/function references.
- Runtime probe should expose 146 GPIO lines plus SDC and HSIC pinctrl groups.
- Hardware smoke tests should cover a BLSP bus, CCI or camera clock pins, SDC pad drive/pull settings, HSIC control pins, GPIO IRQs, and wake on entries from `msm8x74_mpm_map[]`.
