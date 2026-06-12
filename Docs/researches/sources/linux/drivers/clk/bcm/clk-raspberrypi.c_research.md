# Research: sources/linux/drivers/clk/bcm/clk-raspberrypi.c

## Purpose
Implements a clock provider that proxies Raspberry Pi firmware-owned clocks through the common clock framework instead of touching hardware registers directly. It exists because the firmware arbitrates thermal, undervoltage, and shared-clock policy.

## Important APIs/Data Structures
- `struct raspberrypi_clk` stores device-level firmware and auxiliary cpufreq state.
- `struct raspberrypi_clk_data` is the per-clock `clk_hw` wrapper.
- `struct raspberrypi_clk_variant` encodes export policy, criticality, min/max behavior, and clkdev aliases.
- `raspberrypi_clock_property()` is the mailbox property helper used by every firmware interaction.
- CCF ops in `raspberrypi_firmware_clk_ops`.

## Control Flow
`raspberrypi_clk_probe()` finds the firmware node, gets the `rpi_firmware` handle, allocates a onecell provider, and calls `raspberrypi_discover_clocks()`. Discovery asks firmware for the available clock list, filters it through `raspberrypi_clk_variants[]`, and registers exported clocks with `raspberrypi_clk_register()`. Runtime CCF operations call mailbox tags to get/set state and rate. `prepare()` enables the firmware clock and optionally restores max rate for `maximize` clocks; `unprepare()` intentionally lowers rate before disabling because firmware state-off alone does not save enough power.

## Dependencies
- Raspberry Pi firmware mailbox API in `soc/bcm2835/raspberrypi-firmware.h`.
- Platform driver, OF provider, and clkdev alias support.
- Optional creation of a `raspberrypi-cpufreq` child platform device.

## Integration Points
- Compatible string `raspberrypi,firmware-clocks`.
- Publishes a `clk_hw_onecell` provider and, for some clocks, clkdev aliases such as `"cpu0"`.
- Coordinates with firmware-owned clock IDs rather than SoC MMIO.

## Risks
- Behavior depends on firmware semantics that are outside the kernel source; mailbox failures directly break rate or enable operations.
- The driver deliberately deviates from normal CCF expectations by changing rates in `unprepare()`.
- Shared-clock heuristics (`minimize`, `maximize`, `min_rate`) are policy choices and may conflict with unmodeled consumers.

## Test/Build Signals
- Built as a normal module platform driver with `module_platform_driver`.
- Runtime diagnostics are explicit on failed mailbox transactions and unknown firmware clock IDs.
- No in-tree tests are present; successful discovery and provider registration are the main signals.
