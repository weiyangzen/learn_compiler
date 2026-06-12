# Research: sources/linux/drivers/ssb/driver_extif.c

## Purpose
This file implements support helpers for the SSB Broadcom EXTIF core. It provides external interface timing setup, watchdog access, GPIO helpers, clock-control reads, and optional UART discovery.

## Important APIs/Data Structures
Important APIs include `ssb_extif_init()`, `ssb_extif_timing_init()`, `ssb_extif_get_clockcontrol()`, `ssb_extif_watchdog_timer_set()`, `ssb_extif_watchdog_timer_set_wdt()`, `ssb_extif_watchdog_timer_set_ms()`, `ssb_extif_gpio_in()`, `ssb_extif_gpio_out()`, `ssb_extif_gpio_outen()`, `ssb_extif_gpio_polarity()`, `ssb_extif_gpio_intmask()`, and `ssb_extif_serial_init()` under `CONFIG_SSB_SERIAL`.

## Control Flow
Initialization only sets the EXTIF GPIO lock when an EXTIF device exists. Timing initialization enables the programmable interface and writes wait-count registers for flash and external UART access. Serial probing maps the external UART address, performs a loopback-style register existence test, and fills `ssb_serial_port` entries. GPIO and watchdog helpers perform direct EXTIF register access with spinlock protection for masked writes.

## Dependencies
The file depends on SSB register accessors, EXTIF register definitions, serial core register definitions, I/O mapping, and BCM47xx watchdog callback structures.

## Integration Points
`main.c` initializes EXTIF during SSB bus registration. `driver_mipscore.c` uses EXTIF for serial discovery, clock control, and timing setup when available. `embedded.c` and `driver_gpio.c` expose EXTIF GPIO and watchdog functionality through generic SSB and Linux GPIO interfaces.

## Risks
External UART probing maps and unmaps fixed physical regions and assumes legacy register layout. Timing values are derived from a caller-provided nanosecond period, so bad bus clock calculation can misconfigure flash or UART timing. EXTIF GPIO has fewer pins than ChipCommon GPIO and lacks pull-up/pull-down handling.

## Test/Build Signals
Build with `CONFIG_SSB_DRIVER_EXTIF`, plus `CONFIG_SSB_SERIAL` and `CONFIG_SSB_DRIVER_GPIO` for optional paths. Runtime checks include EXTIF timing writes, watchdog tick clamping, GPIO direction/value/interrupt-mask behavior, and serial port detection on boards with external UARTs.
