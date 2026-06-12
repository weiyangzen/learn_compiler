# Research: sources/linux/drivers/usb/mon/usb_mon.h

## Purpose
This header defines the shared internal interface for the USB monitor subsystem. It lets the bus dispatcher, text frontend, binary frontend, and stat frontend share bus state and per-open reader callbacks.

## Important APIs and Data Structures
`struct mon_bus` tracks one USB bus or pseudo bus 0, including debugfs dentries, binary class device, reader list, refcount, event counters, and the underlying `struct usb_bus`. `struct mon_reader` describes one opened frontend and provides submit, error, and complete callbacks. The header declares reader add/delete, bus lookup, text/bin add/delete/init/exit helpers, `mon_fops_stat`, `mon_lock`, and `mon_bus0`.

## Control Flow
Frontends allocate a reader, fill the callback table, and call `mon_reader_add()` under `mon_lock`. `mon_main.c` dispatches USB monitor events by walking `mon_bus.r_list` under the bus spinlock and invoking the reader callbacks.

## Dependencies
The header depends on Linux lists, slab allocation, krefs, spinlocks via included kernel headers, and USB forward declarations supplied by implementation files.

## Integration Points
It is the contract between `mon_main.c`, `mon_text.c`, `mon_bin.c`, and `mon_stat.c`. `mon_bus0` represents all buses, while numbered `mon_bus` instances correspond to concrete USB buses and their debugfs/device-node entries.

## Risks
Locking is split between global `mon_lock` for bus lifetime/refcounts and per-bus spinlocks for reader lists and event dispatch. Incorrect use can race bus removal, reader close, or monitor callbacks from USB core contexts.

## Test and Build Signals
Build signals include all usbmon objects compiling against the same struct definitions. Runtime signals include correct reader counts, stable bus lookup by number, and no use-after-free when open readers survive USB bus removal.
