# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8916.c

## Purpose

This file is the Qualcomm MSM8916 TLMM pin controller description. It supplies static pin, mux-function, and pingroup metadata to the shared Qualcomm `msm_pinctrl` core so device tree nodes with compatible `qcom,msm8916-pinctrl` can expose GPIO, pinmux, pinconf, and GPIO interrupt behavior.

The driver is almost entirely declarative. It describes GPIO pins 0 through 121, then adds special SD-card and QDSD pads for SDC1, SDC2, and QDSD at synthetic pin numbers 122 through 133. Runtime work is delegated to `msm_pinctrl_probe()`.

## Important APIs and Data Structures

- `msm8916_pins[]` is a `struct pinctrl_pin_desc` array listing TLMM pins as `PINCTRL_PIN(id, "GPIO_id")` plus the SDC/QDSD pin descriptors.
- `DECLARE_MSM_GPIO_PINS(pin)` creates one-pin arrays such as `gpio0_pins[]`, which are consumed by `PINCTRL_PINGROUP`.
- `PINGROUP(id, f1, ..., f9)` creates a `struct msm_pingroup` for GPIO pads. It installs GPIO mode plus up to nine mux alternatives, register offsets based on `0x1000 * id`, and standard TLMM bit positions for mux, pull, drive strength, output enable, input/output, and interrupt control.
- `SDC_PINGROUP(pg_name, ctl, pull, drv)` creates non-GPIO pin groups for SD/QDSD pads. These groups have no mux, GPIO, output-enable, or interrupt bits; only pull and drive fields are meaningful.
- `enum msm8916_functions` defines all mux IDs, including the sentinel-style `msm_mux_NA`.
- `msm8916_functions[]` maps each mux ID to a function name and the group list that can select it.
- `msm8916_groups[]` is the authoritative pad-to-function/register table. It contains 122 GPIO pingroups plus SDC1, SDC2, and QDSD groups.
- `msm8916_pinctrl` is the `struct msm_pinctrl_soc_data` passed into the common core. It sets `.ngpios = 122` via `NUM_GPIO_PINGROUPS`.

## Control Flow

Kernel init calls `msm8916_pinctrl_init()` through `arch_initcall()`, which registers `msm8916_pinctrl_driver`. When the platform bus matches `qcom,msm8916-pinctrl`, `msm8916_pinctrl_probe()` calls `msm_pinctrl_probe(pdev, &msm8916_pinctrl)`.

After probe, all functional behavior is in the shared Qualcomm pinctrl implementation. This file's tables drive pin enumeration, mux selection, pin configuration, GPIO registration, and IRQ setup. Module exit unregisters the platform driver.

## Dependencies

- Linux module, Open Firmware, and platform-device APIs from `<linux/module.h>`, `<linux/of.h>`, and `<linux/platform_device.h>`.
- The shared Qualcomm header `pinctrl-msm.h`, which provides `struct msm_pinctrl_soc_data`, `struct msm_pingroup`, `struct pinfunction`, `msm_pinctrl_probe()`, and helper macros such as `PINCTRL_PINGROUP`.
- Device-tree binding compatibility must use `qcom,msm8916-pinctrl`.
- Register layout assumptions are encoded directly in the macros: GPIO control blocks are spaced by `0x1000`, while SDC/QDSD controls use fixed offsets such as `0x10a000`, `0x109000`, and `0x19c000`.

## Integration Points

- Device tree selects this driver through the OF match table and then references group/function names from `msm8916_groups[]` and `msm8916_functions[]`.
- GPIO consumers interact through the gpiochip created by the common core; only GPIO pingroups 0 through 121 count as GPIO lines.
- Interrupt consumers depend on the per-GPIO interrupt bit fields embedded in `PINGROUP`.
- MMC/SD and QDSD consumers rely on the special `sdc1_*`, `sdc2_*`, and `qdsd_*` groups for pull/drive configuration, not GPIO or mux operations.
- Peripheral subsystems represented in mux functions include BLSP SPI/UART/I2C/UIM, CCI/camera clocks, QDSS trace/debug, WCSS, UIM, audio/MI2S/PDM, SSBI, and board-control signals.

## Risks

- The tables are index-sensitive. A mismatch between pin IDs, `gpioN_pins[]`, `PINGROUP(N, ...)`, and `.ngpios` can expose wrong GPIO numbers or route mux writes to the wrong register.
- `SDC_PINGROUP` entries deliberately use `-1` for unsupported fields. Any common-core change that stops treating negative bit positions as unavailable would affect SD/QDSD pads.
- Function names and group names are device-tree ABI. Renaming entries such as `blsp_i2c1`, `qdss_tracedata_a`, or `sdc1_clk` can break existing board DTS files.
- Many GPIOs have `NA` entries and high-numbered debug/test alternatives; adding or reordering mux enum members without updating `msm8916_functions[]` and all `PINGROUP` initializers would silently select wrong functions.
- The file has no SoC detection beyond the OF compatible, so using it for a nearby but different TLMM layout can produce register writes to incorrect offsets.

## Test and Build Signals

- A compile signal is that `pinctrl-msm8916.o` builds without enum/function-name mismatches from `msm_mux_` macro expansion.
- Device-tree validation should confirm all `function` and `groups` strings used by MSM8916 boards exist in this file.
- Boot logs should show the `msm8916-pinctrl` platform driver probing through `msm_pinctrl_probe()` with no missing resource or irq-domain errors.
- Runtime checks should verify GPIO count is 122, while SDC/QDSD synthetic pins are available only for pin configuration.
- Peripheral smoke tests should cover BLSP buses, SD card/eMMC pads, QDSD where present, and GPIO IRQ wake behavior because those paths exercise the major table fields.
