# Research: sources/linux/drivers/pinctrl/intel/pinctrl-geminilake.c

## Purpose

This file describes Intel Gemini Lake SoC pinctrl/GPIO controllers. It supplies per-controller pin lists, mux groups/functions, and community metadata to the shared Intel pinctrl core, selected by ACPI `_UID`.

## Important APIs/Data Structures

- `GLK_*` register offsets describe the Gemini Lake PAD_OWN, PADCFGLOCK, HOSTSW_OWN, GPI_IS, and GPI_IE layout.
- `GLK_COMMUNITY()` uses `INTEL_COMMUNITY_SIZE()` with fixed 32-pad groups and four PAD_OWN registers per group.
- `glk_northwest_soc_data` exposes northwest pins and functions for UART, PWM, and I2C controllers.
- `glk_north_soc_data` exposes north pins and functions for SPI, I2C5-7, and UART0.
- `glk_audio_soc_data` exposes audio pins with no mux functions.
- `glk_scc_soc_data` exposes SCC pins and functions for I2C7, SD card, SDIO, UART1, and eMMC.
- `glk_pinctrl_soc_data` maps ACPI UIDs `"1"` through `"4"` to those four controller descriptions.

## Control Flow

The driver binds to ACPI HID `INT3453`. Probe uses `intel_pinctrl_probe_by_uid`, which selects the correct controller by ACPI `_UID` and delegates to `intel_pinctrl_probe`. The driver registers with `subsys_initcall()`, then unregisters in module exit.

## Dependencies

The file depends on `pinctrl-intel.h` and the generic Intel core for all actual MMIO, GPIO, IRQ, pinmux, pinconf, and PM operations. It uses standard ACPI/platform/module infrastructure.

## Integration Points

Peripheral drivers can request named pin functions such as `i2c0`, `uart0`, `spi0`, `sdcard`, or `emmc` where the relevant `soc_data` defines groups. GPIO integration is generated from fixed-size community metadata rather than explicit `intel_padgroup` tables. ACPI must present `INT3453` with a matching `_UID` for each controller instance.

## Risks

The fixed-size community model assumes uniform 32-pad register grouping, so incorrect `gpp_size` or PAD_OWN register count would affect all generated ranges. Several functions use alternate mode `2` or `3`, and the SCC pins have overlapping SDIO/UART usage; mode mistakes can misroute peripherals. The northwest function names for PWM are spelled `pmw0` through `pmw3` in the function table, which is notable for consumers expecting `pwm*`. UID mapping is critical because each controller has pins numbered from zero within its own instance.

## Test/Build Signals

Build signals are successful compilation against the Intel core and exported ACPI table for `INT3453`. Runtime checks should confirm each `_UID` instance creates a separate pinctrl/GPIO device, the generated GPIO ranges align with 32-pad grouping, muxing of representative I2C/UART/SPI/SCC groups changes PADCFG0 mode, and suspend/resume uses `intel_pinctrl_pm_ops`.
