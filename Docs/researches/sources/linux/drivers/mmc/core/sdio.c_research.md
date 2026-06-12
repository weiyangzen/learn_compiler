# Research: sources/linux/drivers/mmc/core/sdio.c

## Purpose
`sdio.c` implements SDIO and SDIO-combo card attach, initialization, function discovery, bus operations, suspend/resume, runtime PM, and reset behavior. It bridges SDIO command/CIS helpers with the MMC card and Linux device models.

## Important APIs/data structures
The main external entry point is `mmc_attach_sdio()`. Important internal routines include `sdio_read_cccr()`, `sdio_init_func()`, `sdio_enable_4bit_bus()`, `sdio_enable_hs()`, `mmc_sdio_init_uhs_card()`, `mmc_sdio_init_card()`, `mmc_sdio_reinit_card()`, `mmc_sdio_pre_suspend()`, `mmc_sdio_suspend()`, `mmc_sdio_resume()`, `mmc_sdio_hw_reset()`, and `mmc_sdio_sw_reset()`. It uses `struct mmc_card` CCCR/CIS/function arrays and `struct sdio_func` objects from `sdio_bus.c`.

## Control flow
`mmc_attach_sdio()` probes CMD5, selects voltage, attaches `mmc_sdio_ops`, calls `mmc_sdio_init_card()`, enables runtime PM if allowed, initializes each advertised function, adds the card device, and then adds function devices. `mmc_sdio_init_card()` negotiates voltage and optional 1.8 V switching, distinguishes SDIO-only from combo cards, reads CCCR/CIS, applies quirks, initializes combo memory if present, disables card-detect pull-up if requested, and selects UHS/high-speed/4-bit mode.

## Dependencies
The file depends on SDIO register operations (`sdio_ops.h`), CIS parsing (`sdio_cis.h`), SD helpers for combo cards (`sd.h`, `sd_ops.h`), quirks, MMC host/card/bus infrastructure, runtime PM, and sysfs.

## Integration points
It installs `mmc_sdio_ops` as the host bus implementation. It creates `sdio_func` devices through `sdio_alloc_func()`/`sdio_add_func()`, exposes card sysfs attributes via `sdio_type`, and coordinates with SDIO IRQ handling through suspend/resume flags and IRQ thread wakeups.

## Risks
Attach paths are complex: a card can be SDIO-only, combo, nonstandard, removable, runtime-power-managed, or already initialized at 1.8 V. Function devices are only added after the card device, so errors in the middle must clean up both initialized-but-unadded functions and added devices. Suspend requires all function drivers to support PM unless the card can be removed/re-detected. Voltage-switch retries and fallback to SDIO-only combo behavior are important failure points.

## Test/build signals
Signals include successful `sdio.o` compilation, logs without "error whilst initialising SDIO card", correct `/sys/bus/sdio` function devices and modaliases, function driver probing, runtime suspend/resume on `MMC_CAP_POWER_OFF_CARD` hosts, card removal detection, and reset behavior with one versus multiple probed functions.
