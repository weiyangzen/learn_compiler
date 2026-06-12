# Research: sources/linux/drivers/mmc/host/sdhci_am654.c

## Purpose

This file is the SDHCI platform driver for TI AM654-family controllers and related J721E/AM64/AM62 variants. It wraps the generic SDHCI platform layer with TI-specific PHY register programming, output/input tap delay configuration, DLL setup, platform tuning, CQHCI integration, runtime PM, silicon-revision quirks, and device-tree property parsing.

## Important APIs and Data Structures

- `struct sdhci_am654_data` stores the regmap for TI PHY/control registers, per-timing OTAP/ITAP delay selections, DLL parameters, clock buffer and strobe settings, flags, quirks, DLL state, and tuning retry count.
- `struct timing_data td[]` maps MMC timing modes to device properties such as `ti,otap-del-sel-*` and `ti,itap-del-sel-*`, plus the MMC capability to disable if a delay is missing.
- `struct sdhci_am654_driver_data` selects the platform data, flags, and quirks for each compatible or SoC revision.
- `struct window` represents failing tuning windows when calculating a passing ITAP sample point.
- SDHCI op tables include `sdhci_am654_ops`, `sdhci_j721e_8bit_ops`, and `sdhci_j721e_4bit_ops`; platform data adds common SDHCI quirks such as broken preset values and disabled hardware timeout.
- CQE integration uses `sdhci_am654_cqe_add_host()` and `sdhci_am654_cqhci_ops`.

## Control Flow

Probe matches OF compatible data, then may override it for AM65X SR1.0 through `soc_device_match()`. It allocates an SDHCI platform host with private `sdhci_am654_data`, gets the `clk_xin` clock, maps the second MMIO resource as a regmap for PHY/control registers, parses TI properties, parses MMC OF data, applies HS400 descoping for selected AM62PX revisions, overrides MMC host ops for voltage switching and execute tuning, enables runtime PM and the clock, then calls `sdhci_am654_init()`.

`sdhci_am654_init()` clears default output delay, optionally calibrates IO lines, enables IOMUX pins, sets embedded/removable slot type, enables SDR50 tuning, calls `sdhci_setup_host()`, adds CQHCI, reads OTAP/ITAP delays, optionally disables HS400, and finally calls `__sdhci_add_host()`.

Clock changes go through `sdhci_am654_set_clock()` or the J721E 4-bit variant. The AM654 path disables DLL, calls the generic `sdhci_set_clock()`, programs OTAP and HS400 strobe selection, chooses DLL mode for high-speed timings and clocks at or above 50 MHz, otherwise uses delay-chain mode, writes ITAP delay, and updates clock buffer selection. DLL setup programs PHY frequency fields, trim/current/drive strength, enables DLL, and polls for lock.

Tuning uses platform logic instead of generic SDHCI tuning when `platform_execute_tuning` is set. It sweeps 32 ITAP delay values with `mmc_send_tuning()`, records failing windows, chooses the midpoint of the largest passing window, retries up to `RETRY_TUNING_MAX`, writes the selected ITAP, and saves it for the current timing mode. The MMC `execute_tuning` wrapper then resets CMD/DATA after generic tuning to clear residual tuning data.

Runtime suspend marks retune needed unless tuning mode 3 is used, suspends CQHCI, calls `sdhci_runtime_suspend_host()`, and disables the clock. Runtime resume enables the clock, restores TI control/PHY state, resumes SDHCI and CQHCI.

## Dependencies

The driver depends on the SDHCI platform layer, generic SDHCI helpers, CQHCI/SDHCI-CQHCI integration, Linux regmap, clocks, runtime PM, OF/property APIs, SoC revision matching, and polling helpers. Device-tree properties supply timing delays and PHY configuration.

## Integration Points

- Integrates with the generic core through `sdhci_pltfm_init()`, `sdhci_setup_host()`, `__sdhci_add_host()`, SDHCI op callbacks, and MMC host op overrides.
- Integrates CQE by allocating a `cqhci_host`, pointing it at `host->ioaddr + 0x200`, setting CQHCI quirks/caps, and calling `cqhci_init()`.
- Device-tree compatibles select AM654, J721E 8-bit, J721E 4-bit, AM64, and AM62 behavior.
- Runtime PM system sleep is delegated through `pm_runtime_force_suspend()` and `pm_runtime_force_resume()`.

## Risks

PHY timing is highly board and silicon dependent. Missing or wrong OTAP/ITAP properties can remove capabilities or cause tuning failures. DLL lock polling and IO calibration timeouts can break initialization or resume. The 1.8 V suppression quirk intentionally bypasses the normal SDHCI voltage bit behavior and must match board wiring. CQE IRQ filtering must not hide non-CQE interrupts when CQE is off. Tuning state `tuning_loop` is reset during init but repeated tuning behavior depends on retry accounting.

## Test/Build Signals

Build signals require this platform driver plus SDHCI platform and CQHCI support. Runtime probe should show successful clock, regmap, DT parsing, CQHCI init, and host registration. Useful tests cover legacy, HS, SDR50/SDR104, DDR50, HS200, HS400, 4-bit and 8-bit variants, tuning retries, CQE I/O, runtime suspend/resume, and silicon-revision HS400 descoping. Failure logs include DLL relock failures, missing mandatory `ti,otap-del-sel-legacy`, invalid driver strength, power-on failure, and ITAP tuning failure.
