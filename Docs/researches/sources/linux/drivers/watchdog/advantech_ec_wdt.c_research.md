# Research: sources/linux/drivers/watchdog/advantech_ec_wdt.c

## Purpose
This driver supports Advantech products with an ITE-based embedded controller watchdog. It uses fixed ISA I/O ports to probe the EC, program watchdog delays, start/stop the timer, and reset the countdown.

## Important APIs/Data Structures
The key operations are `adv_ec_wdt_start()`, `adv_ec_wdt_stop()`, `adv_ec_wdt_ping()`, and `adv_ec_wdt_set_timeout()`, wired through `adv_ec_wdt_ops`. `adv_ec_wdt_dev` is the single `struct watchdog_device`, with 1 to 6000 second timeout range. `adv_ec_wdt_timing_gate()`, `adv_ec_wdt_outb()`, and `adv_ec_wdt_inb()` serialize EC access with a minimum 10 ms gap.

## Control Flow
Module init first requests the EC I/O range, sends `EC_CMD_EC_PROBE`, and requires the `EC_MAGIC` response. If present, it registers an ISA driver. Probe devm-requests the EC ports, applies the optional `timeout` module parameter through `watchdog_init_timeout()`, arranges stop-on-reboot and stop-on-unregister, and registers the watchdog device. Start programs reset delay registers in 100 ms units and sends `EC_CMD_WDT_START`; ping sends `EC_CMD_WDT_RESET`; stop sends `EC_CMD_WDT_STOP`.

## Dependencies
The file depends on ISA driver registration, I/O-port access, watchdog core APIs, module parameters, and sleep timing through `usleep_range()`/`ktime`.

## Integration Points
It is selected by `ADVANTECH_EC_WDT`, built as `advantech_ec_wdt.o`, and exposes a standard watchdog-core device to userspace. The driver intentionally supports only Advantech boards with the expected ITE EC protocol.

## Risks
The EC is accessed at fixed ports `0x299`/`0x29a`; platforms with different EC mappings are unsupported. Timing gate correctness matters because the EC requires delays between I/O operations. Timeout values are multiplied by 10 into a 16-bit EC delay, so range enforcement by watchdog core is important.

## Test/Build Signals
Build signals include `CONFIG_ADVANTECH_EC_WDT` selecting `WATCHDOG_CORE` and `ISA_BUS_API`. Runtime signals include successful magic probe, exclusive port reservation, watchdog registration, timeout programming to high/low EC registers, and stop-on-reboot/unregister behavior.
