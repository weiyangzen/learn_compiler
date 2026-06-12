# Research: sources/linux/drivers/char/ttyprintk.c

## Purpose
Provides a pseudo-TTY whose writes are reformatted into `printk()` lines. It is meant for injecting userspace-originated messages into the kernel log stream, typically to correlate boot or service events with kernel logs.

## Important APIs/Data Structures
- `struct ttyprintk_port`: wraps a `tty_port` with a spinlock used to serialize buffering and flushes.
- `tpk_buffer`, `tpk_curr`, `TPK_STR_SIZE`, `TPK_PREFIX`: the global line-assembly state and formatting policy.
- `tpk_printk()`: main formatter that normalizes line endings, inserts line boundaries, and fragments oversized input.
- `ttyprintk_ops` and `tpk_port_ops`: TTY layer callback tables.
- `ttyprintk_console`: console registration object used so the TTY appears as a console-class driver.

## Control Flow
`ttyprintk_init()` allocates and configures a one-port TTY driver, initializes the port, registers the driver, and then registers a console wrapper. At runtime, `tpk_open()` and `tpk_close()` delegate to `tty_port_open()` / `tty_port_close()`. `tpk_write()` takes the per-port spinlock, hands bytes to `tpk_printk()`, and returns the count written. `tpk_printk()` appends bytes into the temporary buffer, flushes on newline or carriage-return boundaries, and forces a split with a trailing backslash when the temporary buffer fills. Port shutdown flushes any partial line before teardown. Module exit unregisters the console and TTY driver and destroys the port.

## Dependencies
- TTY core: `tty_alloc_driver()`, `tty_register_driver()`, `tty_port_*()` helpers, and tty operations wiring.
- Console core for `register_console()` / `unregister_console()`.
- Kernel logging through `printk()`.

## Integration Points
The driver exposes `/dev/ttyprintk` through the tty/console infrastructure rather than a misc device. All written data enters the normal kernel log path with severity controlled by `CONFIG_TTY_PRINTK_LEVEL`, so downstream log collectors and consoles see the output as ordinary printk traffic.

## Risks
The implementation uses one global formatting buffer and counter, so there is no per-open isolation; interleaving from multiple writers is serialized but still merged into a single stream. Data is transformed deliberately, so callers cannot rely on byte-exact echo semantics. Oversized messages are fragmented, which is acceptable for logging but can surprise tools expecting original line boundaries.

## Test/Build Signals
Build success depends on TTY and console APIs matching the driver’s use of `tty_port` and driver flags. Runtime signals are successful driver registration, presence of the tty node, and observed kernel-log lines prefixed with the configured printk level and `[U]`. Shutdown should flush partial lines rather than silently dropping them.
