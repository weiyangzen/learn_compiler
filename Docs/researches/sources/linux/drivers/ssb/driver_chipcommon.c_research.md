# Research: sources/linux/drivers/ssb/driver_chipcommon.c

## Purpose
This file implements support for the Broadcom SSB ChipCommon core. It manages clock modes, power-control timing, watchdogs, GPIO register helpers, bus timing, and optional UART discovery.

## Important APIs/Data Structures
Key exported or shared APIs include `ssb_chipcommon_init()`, `ssb_chipco_set_clockmode()`, `ssb_chipco_suspend()`, `ssb_chipco_resume()`, clock-control helpers, watchdog helpers, `ssb_chipco_gpio_*()` helpers, and `ssb_chipco_serial_init()` under `CONFIG_SSB_SERIAL`. Internal helpers calculate slow clock sources, frequency limits, fast power-up delays, and masked ChipCommon register writes.

## Control Flow
Initialization checks for a ChipCommon device, initializes GPIO locking, reads status on newer revisions, clears pull-up/down state on revision 20 or later, initializes the PMU, configures power control, forces fast clock mode, computes fast power-up delay, and records watchdog timing for native SSB buses. GPIO and watchdog calls later choose direct ChipCommon registers and protect read-modify-write operations with spinlocks. Serial initialization derives UART clocking from PLL and revision-specific settings, then fills `ssb_serial_port` descriptors.

## Dependencies
The file depends on SSB core register accessors, SSB register definitions, PCI helpers for crystal control on PCI-backed devices, PMU helpers from `driver_chipcommon_pmu.c`, and optional BCM47xx watchdog/serial support.

## Integration Points
`main.c` initializes ChipCommon during bus registration and calls suspend/resume hooks during bus PM. `embedded.c` exposes bus-level watchdog and GPIO wrappers using these helpers. `driver_gpio.c` turns the ChipCommon GPIO register helpers into a Linux gpiochip and, on embedded systems, an IRQ domain.

## Risks
Clock and power-control behavior is highly revision-dependent, with early cores, PMU cores, and PCI-backed devices taking different paths. GPIO operations rely on masked read-modify-write sequences, so locking is required when multiple consumers share pins. Watchdog tick conversion depends on correct ALP/control clock discovery. UART setup touches clock override bits and assumes correct ChipCommon capability fields.

## Test/Build Signals
Build with `CONFIG_SSB`, plus `CONFIG_SSB_SERIAL` and `CONFIG_SSB_DRIVER_GPIO` for optional paths. Runtime validation should cover ChipCommon revisions before and after 10 and 20, PMU and non-PMU cores, watchdog registration, GPIO input/output/pulls/interrupt mask registers, suspend/resume clock mode changes, and serial port enumeration on supported boards.
