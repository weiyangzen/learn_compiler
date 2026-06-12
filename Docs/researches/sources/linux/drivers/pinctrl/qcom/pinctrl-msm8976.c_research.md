# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-msm8976.c

## Purpose

This file describes the Qualcomm MSM8976 TLMM pin controller for the common `msm_pinctrl` framework. It provides the pin descriptor table, mux function catalog, pingroup register metadata, GPIO count, special SDC/QDSD pads, OF match data, and platform-driver registration.

The file is declarative. It matches `qcom,msm8976-pinctrl` and delegates runtime setup to `msm_pinctrl_probe()`.

## Important APIs and Data Structures

- `REG_BASE` and `REG_SIZE` are used by `PINGROUP` to compute GPIO register offsets as `REG_BASE + REG_SIZE * id`.
- `PINGROUP(id, f1, ..., f9)` creates GPIO `struct msm_pingroup` records with GPIO mode, nine alternate mux slots, control and interrupt register offsets, and bit positions for mux, pull, drive strength, output enable, GPIO value, and interrupt configuration.
- `SDC_QDSD_PINGROUP(pg_name, ctl, pull, drv)` creates non-GPIO groups for SDC/QDSD pads with disabled mux/GPIO/IRQ fields and enabled pull/drive fields.
- `msm8976_pins[]` contains GPIO descriptors and synthetic SDC/QDSD descriptors.
- SDC1 synthetic pin IDs are 145 through 148; SDC2 IDs are 149 through 151; QDSD IDs are 152 through 157.
- `enum msm8976_functions`, `msm8976_functions[]`, and `msm8976_groups[]` define mux IDs, public function-to-group mappings, and pin-to-register mappings.
- `msm8976_pinctrl` sets `.ngpios = 145`, so GPIO lines end before the SDC/QDSD synthetic pins.

## Control Flow

`msm8976_pinctrl_init()` runs through `arch_initcall()` and registers `msm8976_pinctrl_driver`. OF matching on `qcom,msm8976-pinctrl` calls `msm8976_pinctrl_probe()`, which passes `msm8976_pinctrl` to the shared probe.

After that, pinctrl operations are table-driven inside the common Qualcomm driver. Module exit unregisters the platform driver.

## Dependencies

- Linux module, OF, and platform-device APIs.
- `pinctrl-msm.h` for shared Qualcomm pinctrl data structures, helper macros, and `msm_pinctrl_probe()`.
- Device tree compatible `qcom,msm8976-pinctrl`.
- TLMM register layout with GPIO blocks spaced by `0x1000`.
- Fixed SDC/QDSD control offsets: SDC1 at `0x10a000`, SDC2 at `0x109000`, and QDSD at `0x19c000`.

## Integration Points

- Device tree states use the function and group names exported by `msm8976_functions[]` and `msm8976_groups[]`.
- GPIO clients see 145 GPIOs registered by the common core.
- MMC/eMMC integration uses `sdc1_clk`, `sdc1_cmd`, `sdc1_data`, `sdc1_rclk`, `sdc2_clk`, `sdc2_cmd`, and `sdc2_data`.
- QDSD integration uses `qdsd_clk`, `qdsd_cmd`, and four `qdsd_data*` groups.
- Peripheral mux families include BLSP SPI/UART/I2C, CCI camera I2C, QDSS trace, WCSS, UIM, MI2S/PDM/slimbus, modem/navigation timing, and clock outputs.

## Risks

- `.ngpios = 145` is critical because special SDC/QDSD pin descriptors begin at ID 145. Exposing them as GPIOs would create invalid GPIO operations.
- `REG_BASE` is zero in this file, but it still affects all register calculations. Future edits that change base or size must be checked against every GPIO group.
- The `SDC_QDSD_PINGROUP` macro lacks `intr_target_kpss_val`, unlike some sibling SDC macros. This relies on the common structure initialization remaining acceptable with default zero for that field.
- Sparse `NA` mux alternatives in the GPIO table must keep their position because mux function values are hardware selector values.
- Device-tree names are ABI; changes to strings such as `blsp_spi8`, `sdc3`, `wsa_vi`, or `qdsd_data0` can break boards.

## Test and Build Signals

- Compilation should catch missing enum entries caused by `msm_mux_*` macro expansion.
- Boot should bind the platform driver and show a gpiochip with 145 GPIO lines.
- Pinctrl debugfs should show SDC/QDSD groups as groups but not GPIOs.
- Runtime coverage should include BLSP muxing, GPIO interrupts, SDC1 return-clock configuration, SDC2, QDSD pull/drive configuration, and representative camera/audio/WCSS pin states.
- DTS validation should confirm board pinctrl states use names present in this file.
