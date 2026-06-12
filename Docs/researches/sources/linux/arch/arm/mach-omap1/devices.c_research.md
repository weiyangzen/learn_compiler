# Research: sources/linux/arch/arm/mach-omap1/devices.c

## Purpose
Shared OMAP1 platform-device registrar. It handles generic on-chip peripherals such as MMC, uWire, RNG, RTC, SRAM/clock late init, and watchdog registration so board files only need to supply policy data.

## Important APIs/Data Structures
- `omap1_init_mmc()`: common MMC controller registration entry point.
- `omap_mmc_add()`: builds `platform_device` objects and resource tables for `mmci-omap`.
- Static platform devices for RTC, uWire, RNG, and watchdog.
- `omap1_mmc_mux()`: shared pin-mux helper that configures controller-specific pins before registration.

## Control Flow
- `omap1_init_mmc()` iterates board-supplied controller descriptors, applies muxing, derives base/IRQ/DMA resources by controller index and CPU family, and allocates the platform devices.
- `omap1_init_devices()` runs as an `arch_initcall`, initializes SRAM and late clocks, then registers generic always-on peripherals in alphabetical helper order.
- `omap_init_wdt()` runs later as a `subsys_initcall`, wiring reset-source reporting into the watchdog platform data.

## Dependencies
- Depends on `mux.h`, `mmc.h`, `clock.h`, `sram.h`, `hardware.h`, and `common.h`.
- Consumed by board files such as Nokia 770, PalmTE, and SX1 through `omap1_init_mmc()`.

## Integration Points
- Board files hand this module `omap_mmc_platform_data`; in return it hides resource creation, pin muxing, and controller feature flags.
- The watchdog path ties into `omap1_get_reset_sources()` implemented elsewhere in the OMAP1 support stack.

## Risks
- MMC controller 2 handling is conditional on `cpu_is_omap16xx()`, so a board using the wrong controller index would quietly fail to register.
- `omap1_mmc_mux()` hard-codes mux selections and some 1710-specific feedback-clock behavior; that makes it shared but still hardware-fragile.
- Platform devices are created dynamically, so partial failures need to unwind correctly to avoid leaked or half-registered devices.

## Test/Build Signals
- Build signals are successful compilation of optional RTC, uWire, RNG, MMC, and watchdog blocks.
- Runtime signals include `mmci-omap`, `omap_rtc`, `omap_uwire`, `omap_rng`, and `omap_wdt` device registration on compatible SoCs.
