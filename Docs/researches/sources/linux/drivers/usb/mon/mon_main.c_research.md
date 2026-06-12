# Research: sources/linux/drivers/usb/mon/mon_main.c

## Purpose
This file is the core usbmon dispatcher and lifecycle manager. It registers monitor hooks with USB core, creates per-bus monitor state, dispatches URB submit/error/complete events to open readers, and tears down bus/frontend state.

## Important APIs and Data Structures
The file owns global `mon_lock`, pseudo bus `mon_bus0`, and the private `mon_buses` list. It provides `mon_reader_add()`, `mon_reader_del()`, and `mon_bus_lookup()`. It registers `struct usb_mon_operations mon_ops_0` and a USB bus notifier.

## Control Flow
Module init initializes text and binary frontends, creates bus 0, registers USB monitor callbacks, creates monitor buses for existing USB buses, and installs a notifier for future bus add/remove events. USB core invokes submit/error/complete callbacks, which dispatch to the concrete bus and bus 0 reader lists. Bus removal deletes frontend entries, dissolves the `usb_bus` link, and drops references. Module exit unregisters the notifier and monitor hooks, removes all bus frontends, and exits child frontends.

## Dependencies
The file depends on USB core monitor hooks, USB bus IDR locking, bus notifiers, mutexes, spinlocks, krefs, and the text/bin/stat interfaces declared in `usb_mon.h`.

## Integration Points
Text and binary open paths use `mon_reader_add()` and `mon_reader_del()` to receive events. `mon_text_add()` and `mon_bin_add()` are called for bus 0 and every real USB bus. The `monitored` flag in `struct usb_bus` is toggled to enable USB core event generation.

## Risks
The design relies on precise lifetime ordering between USB bus removal and open monitor readers. `mon_dissolve()` clears `ubus->mon_bus` without a full IRQ synchronization primitive, so comments acknowledge a known limitation. Leaking is forced if module exit finds outstanding readers.

## Test and Build Signals
Runtime signals include successful module load, creation of bus 0 monitor endpoints, new endpoints appearing when host controllers register buses, event counters increasing during USB traffic, and safe behavior when USB buses are removed while readers are open.
