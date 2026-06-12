# Research: sources/linux/drivers/watchdog/ie6xx_wdt.c

## Purpose
Intel Atom E6xx platform watchdog driver using an I/O-port resource exported by a platform device. It programs the SCH watchdog preload/reload registers and exposes the standard watchdog core interface, plus optional debugfs register dumps.

## Important APIs/data structures
- `ie6xx_wdt_data` stores the watchdog base I/O port, an `unlock_sequence` spinlock, and optional debugfs dentry.
- `ie6xx_wdt_dev` is a static `struct watchdog_device` with 1 to 600 second limits.
- `ie6xx_wdt_ops` implements `start`, `stop`, `ping`, and `set_timeout`.
- Module parameters: `timeout`, `nowayout`, and `resetmode`.

## Control flow
Probe claims the IORESOURCE_IO range, records `sch_wdtba`, initializes the spinlock, warns if `WDTLR` reports a locked watchdog, creates debugfs, and registers the watchdog device. Timeout programming calculates a 33 MHz based preload, writes `WDTCR`, `PV1`, `PV2`, and reload/status bits through the required unlock sequence. Start sets the timeout then writes `WDT_ENABLE`; stop refuses locked hardware and otherwise clears `WDTLR`; ping writes reload after unlocking. Remove stops the watchdog, unregisters it, removes debugfs, and releases the I/O region.

## Dependencies
Depends on platform-device resource discovery, x86-style `inb/outb/outl` I/O access, watchdog core registration, spinlocks to protect the unlock sequence, and optional `CONFIG_DEBUG_FS`/seq_file support.

## Integration points
Binds as `platform:ie6xx_wdt` via a late initcall. The watchdog core provides `/dev/watchdog*`; debugfs exposes `/sys/kernel/debug/ie6xx_wdt` when enabled. Board/platform code must supply the I/O resource.

## Risks
The unlock sequence must not be interleaved, so missed locking can corrupt register writes. `ie6xx_wdt_stop(NULL)` relies only on global state and returns `-1` rather than a typed errno when locked. `resetmode` is a raw bitmask module parameter, so invalid combinations can alter reset behavior. Existing locked hardware cannot be stopped.

## Test/build signals
Builds when the corresponding watchdog Kconfig symbol and platform support are enabled. Runtime signals include successful I/O region reservation, watchdog registration, debugfs register values, and warnings for locked hardware. Functional testing needs hardware or emulation that exposes the E6xx watchdog ports.
