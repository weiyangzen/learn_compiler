# Research: sources/linux/drivers/usb/usbip/stub_main.c

## Purpose
This file is the module entry point and busid manager for the USB/IP host driver. It controls which physical USB bus IDs may be exported and owns shared cleanup helpers for stub URB private data.

## Important APIs and Data Structures
It defines `stub_priv_cache`, a fixed `busid_table[MAX_BUSID]`, global `busid_table_lock`, and per-entry `busid_lock`. Public helpers include `get_busid_priv()`, `put_busid_priv()`, `del_match_busid()`, `stub_free_priv_and_urb()`, and `stub_device_cleanup_urbs()`. Driver attributes are `match_busid` and `rebind`.

## Control Flow
Module init initializes the busid table, creates the `stub_priv` cache, registers `stub_driver`, and creates driver sysfs files. Userspace writes `add <busid>` or `del <busid>` to control the export table. `rebind` marks a device as normal and asks the driver core to attach another driver. Cleanup pops URB private records from all stub lists, kills outstanding URBs, frees setup packets, transfer buffers, SG lists, URB arrays, and cache objects. Module exit removes sysfs files, deregisters the USB driver, triggers rebinds, and destroys the cache.

## Dependencies
The file depends on USB device-driver registration, driver sysfs attributes, scatterlist free helpers, slab caches, spinlocks, and `stub_driver` from `stub_dev.c`.

## Integration Points
`stub_dev.c` uses the busid table to decide whether to bind devices and uses cleanup helpers during connection shutdown. `stub_rx.c` allocates `stub_priv` objects from the cache. `stub_tx.c` returns completed private records to cleanup.

## Risks
The fixed 16-entry table limits simultaneous exports. Lock ordering across global and per-entry locks must remain consistent. Rebind behavior differs for built-in versus module builds. The source snapshot has an extra closing brace near `stub_device_rebind()`, which is a build risk in this corpus.

## Test and Build Signals
Build signals include successful registration of `usbip-host` and creation of `match_busid` and `rebind` attributes. Runtime signals include adding/deleting busids, devices binding only when listed, URBs freed on shutdown, and devices reattaching to normal drivers after module removal or explicit rebind.
