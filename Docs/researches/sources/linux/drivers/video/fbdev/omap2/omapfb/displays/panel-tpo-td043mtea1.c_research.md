# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/displays/panel-tpo-td043mtea1.c

## Purpose
This file implements the SPI sideband and power-control driver for a TPO TD043MTEA1 800x480 DPI LCD panel. It combines OMAP DSS display registration with regulator, reset GPIO, mirror, mode, gamma, and sleep/resume handling.

## Important APIs/Data Structures
- `struct panel_drv_data` stores DSS display state, upstream DPI source, current video timings, SPI device, VCC regulator, reset GPIO, gamma table, mode, mirror flags, and PM state flags.
- `tpo_td043_timings` defines the fixed 800x480 DPI mode and signal polarities.
- `tpo_td043_write()` formats a 16-bit SPI transfer where the address occupies high bits and bit 8 marks a write.
- `tpo_td043_write_gamma()` spreads twelve 10-bit gamma values across registers `0x11` through `0x1f`.
- Device attributes `vmirror`, `mode`, and `gamma` expose panel-specific control over sysfs.
- `tpo_td043_ops` provides DSS display callbacks, including horizontal mirror support through `set_mirror` and `get_mirror`.

## Control Flow
Probe requires DT, sets SPI to 16-bit `SPI_MODE_0`, allocates state, finds the upstream DSS source, initializes default 800x480 mode and gamma table, obtains the `vcc` regulator and reset GPIO, creates the sysfs attribute group, initializes `dssdev`, and registers the display. Each failure path unwinds source references and sysfs state as needed.

Enable validates connection and current state, configures data lines if available, programs DPI timings, enables the upstream DPI source, and powers on the panel unless the SPI device is suspended. `tpo_td043_power_on()` enables the regulator, waits 160 ms, deasserts reset, writes mode and power-control registers, restores mirror bits, writes gamma, and marks the panel powered. Disable reverses the display path by disabling DPI first, then powering the panel off if SPI is available; power off writes standby values, asserts reset, waits for at least two vsyncs, and disables the regulator.

The SPI PM callbacks explicitly power the panel off before suspend, remember whether it had been powered, and restore programming on resume if needed. This coordinates with the display enable path's `spi_suspended` guard.

## Dependencies
- Linux SPI, regulator, GPIO descriptor, PM sleep, sysfs, delay, and module APIs.
- OMAP DSS public display interfaces and upstream DPI callbacks.
- DT endpoint lookup through `omapdss_of_find_source_for_first_ep()`.

## Integration Points
- Registered as SPI driver `panel-tpo-td043mtea1`, matching OF compatible `omapdss,tpo,td043mtea1`.
- Creates panel-specific sysfs attributes on the SPI device kobject.
- Registers a DPI `omap_dss_device` with OMAP DSS and delegates transport to `in->ops.dpi`.
- Uses `devm_regulator_get()` and `devm_gpiod_get()` for board-level power/reset resources.

## Risks
- Sysfs `gamma_store()` accepts unsigned values and truncates to `u16`; it does not enforce the intended 10-bit range.
- Sysfs `mode_store()` writes the hardware register but ignores the return value from `tpo_td043_write()`.
- Mirror and gamma sysfs writes can touch SPI while display power state is not explicitly checked, so board behavior depends on the panel tolerating these writes or users only writing while powered.
- `data_lines` is present but not populated in this file, limiting recommended-bpp/data-line accuracy unless set elsewhere.
- Power sequencing uses fixed sleeps; boards with slower rails or different reset behavior may need timing changes.

## Test and Build Signals
- Build validation requires the panel driver, SPI, regulator, GPIO, and OMAP fbdev DSS support.
- Probe success depends on DT endpoint lookup, regulator/reset resources, sysfs group creation, and display registration.
- Runtime validation should exercise regulator/reset sequencing, sysfs `vmirror`, `mode`, and `gamma`, enable/disable cycles, and system suspend/resume where SPI resumes after DSS state changes.
