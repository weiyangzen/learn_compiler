# Research: sources/linux/drivers/s390/char/sclp_con.c

## Purpose
Implements the SCLP line-mode kernel console used for printk output on s390 SCLP/VT220 console configurations.

## Important APIs/Data Structures
Uses lists of free pages and output `struct sclp_buffer` objects from `sclp_rw`. Global state includes `sclp_conbuf`, `sclp_con_outqueue`, `sclp_con_queue_running`, a flush timer, and panic/reboot notifiers. Registers a `struct console` named `ttyS`.

## Control Flow
Console init checks console type, initializes `sclp_rw`, allocates `sclp_console_pages` DMA pages, sets a timer, installs notifiers, and registers the console. `sclp_console_write()` formats data through `sclp_write()`, allocates buffers as needed, emits full buffers, and starts a short timer for partial lines. Completion callbacks recycle pages and continue queued output.

## Dependencies
Depends on `sclp_rw`, `sclp_tty_driver`, console registration, panic/reboot notifiers, timers, spinlocks, and `sclp_sync_wait()`.

## Integration Points
Connects printk to SCLP Write Event Data. Its console device points at the SCLP tty driver so `/dev/console` can map to the matching tty.

## Risks
Buffer pressure can either wait or drop older buffers based on `sclp_console_drop`; drops increment `sclp_console_full`. Panic paths skip if the console lock is already held to avoid deadlock.

## Test/Build Signals
Runtime signals include early console registration, visible printk output, sysfs drop/full counters from `sclp.c`, flush on panic/reboot, and no stalls when buffers fill.
