# Research: sources/linux/drivers/bcma/driver_chipcommon.c

## Purpose

This file implements the main BCMA ChipCommon driver. It discovers flash topology, initializes PMU-dependent and GPIO-related chipcommon state, exposes watchdog and GPIO helper operations, and prepares serial-port metadata for MIPS-based systems.

## Important APIs/Data Structures

- Core exported helpers:
  - `bcma_chipco_get_alp_clock()`
  - `bcma_chipco_watchdog_register()`
  - `bcma_core_chipcommon_early_init()`
  - `bcma_core_chipcommon_init()`
  - `bcma_chipco_watchdog_timer_set()`
  - GPIO helpers such as `bcma_chipco_gpio_out()`, `bcma_chipco_gpio_outen()`, and `bcma_chipco_gpio_control()`
  - `bcma_chipco_serial_init()` under `CONFIG_BCMA_DRIVER_MIPS`
- Internal helpers determine watchdog capabilities/tick rate and detect flash type.
- Operates primarily on `struct bcma_drv_cc`, the ChipCommon driver state embedded in the BCMA bus.

## Control Flow

- `bcma_core_chipcommon_early_init()` is the early, idempotent phase. It initializes the GPIO spinlock, reads chip status/capability registers, performs PMU early init if present, and on SoC hosts detects attached flash type.
- `bcma_core_chipcommon_flash_detect()` switches on the flash capability bits and delegates to serial, parallel, or NAND flash helpers.
- `bcma_core_chipcommon_init()` performs the full setup once: it reuses early init, programs some pull-up/pull-down defaults on newer cores, initializes the PMU if present, configures LED timing from SPROM when available, computes watchdog ticks-per-ms, and marks setup complete.
- Watchdog support chooses between PMU-backed and classic ChipCommon watchdog registers depending on chip/revision quirks. Registration packages the callbacks into a `bcm47xx_wdt` platform device.
- GPIO accessor helpers all perform masked register updates, typically under `cc->gpio_lock`.
- `bcma_chipco_serial_init()` derives UART base clocking from ALP frequency, programs UART clock-source control bits, obtains the shared IRQ line, and fills `cc->serial_ports[]`.

## Dependencies

- Depends on the PMU file (`driver_chipcommon_pmu.c`), flash helpers (`*_pflash.c`, `*_sflash.c`, `*_nflash.c`), public BCMA register definitions, and Broadcom watchdog platform data.
- Uses SPROM data from the parent bus and may inspect host type to decide flash probing.

## Integration Points

- Serves as the hub for several other listed BCMA files: PMU, flash helpers, GPIO, and MIPS all depend on ChipCommon state.
- Creates a watchdog platform device and prepares flash platform devices indirectly through subordinate helpers.
- Exports GPIO helper functions consumed by `driver_gpio.c`.

## Risks

- Chip/revision-specific conditionals are dense. A wrong capability or revision check can mis-detect flash, watchdog, or GPIO behavior.
- Watchdog behavior varies between PMU-backed and non-PMU-backed chips, including edge-case timer-value handling.
- The serial initialization path assumes specific ChipCommon revision ranges and clock semantics; unsupported revisions are rejected.

## Test/Build Signals

- Multiple exported symbols and downstream use across BCMA drivers are strong build-time signals.
- Runtime signals include flash-detection logs, watchdog platform-device registration, and initialized serial-port metadata on supported MIPS systems.
