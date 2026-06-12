# Research: sources/linux/drivers/gpib/lpvo_usb_gpib/lpvo_usb_gpib.c

## Purpose
This file implements a linux-gpib driver for LPVO USB-GPIB adapters using an FTDI-style USB bulk transport and the adapter's textual/binary command protocol. It also includes a modified USB skeleton character-device layer for raw adapter access.

## Important APIs/data structures
The gpib_common side is `usb_gpib_interface`, with callbacks for attach, detach, read, write, command, line control, EOS, parallel poll, status, addressing, and timing. `struct usb_gpib_priv` stores EOS configuration, cached timeout, and a pointer to the underlying `struct lpvo`. The USB transport state is `struct lpvo`, containing USB device/interface pointers, bulk URB/buffer state, endpoint addresses, error state, kref, locks, write throttling semaphore, submitted URB anchor, and read wait queue. Global arrays map up to `MAX_DEV` USB minors to interfaces for later gpib attach.

## Control flow
USB probe allocates `struct lpvo`, finds bulk endpoints, registers an optional raw character device, sets FTDI latency, and registers the gpib_common driver when the first USB minor appears. gpib attach selects a USB adapter by device path, bus/devnum, or configured USB minor, opens the underlying USB object, sends adapter initialization commands, enables debug/extended mode, disables automatic REN after IFC, clears REN, and disables first-byte timeout. Detach sends adapter-off, releases the USB object, and frees gpib private state.

GPIB commands are sent byte-by-byte using `IBc`. Reads either use a special single-byte command or parse a DLE/STX framed multi-byte stream, handling DLE escaping, DLE/ETX/ACK termination, EOS matching in software, overflow flushing, and untalk cleanup. Writes build a DLE/STX data frame and expect a single ACK, then send unlisten. Line controls use extended debug commands to read/modify line bits. The USB skeleton layer serializes reads/writes with `io_mutex`, tracks URB errors, discards FTDI status bytes on reads, anchors writes, and handles disconnect/suspend/reset cleanup.

## Dependencies
The driver depends on `gpibP.h`, Linux USB core APIs, URB/bulk endpoint APIs, kref, mutex/semaphore/spinlock/wait queues, usercopy APIs for optional raw device access, and module USB-driver registration. It intentionally has an empty USB ID table because the common FTDI ID is normally owned by `ftdi_sio`.

## Integration points
The USB core calls `lpvo_probe()` and `lpvo_disconnect()`. gpib_common sees the `lpvo_usb_gpib` interface only while at least one USB minor is registered. `gpib_match_device_path()` allows stable attach by sysfs path. The adapter protocol bridges gpib_common operations to LPVO commands such as `IB`, `IB?`, `IBB`, `IBS`, `IBZ`, `IBDC`, and framed data writes.

## Risks
The USB ID table is empty, so automatic binding requires user configuration or dynamic IDs. `mutex_init(&minors_lock)` is called in every probe, which can reset a global mutex while other devices exist. `lpvo_do_write()` allocates `writesize` bytes but copies `count` bytes, so requests larger than `MAX_TRANSFER` risk buffer overflow. `usb_gpib_write()` does not escape DLE bytes despite the framed protocol. Several gpib callbacks are stubs returning success or zero, so addressing, serial poll response, parallel poll configuration, and T1 delay are incomplete. The read parser uses software EOS regardless of whether `REOS` is enabled, because it compares every byte to `pd->eos`.

## Test/build signals
Build signals are successful compilation with USB and gpib_common enabled. Runtime signals include manual device binding, raw minor registration, gpib attach by path/minor, ACK responses to initialization commands, successful framed reads/writes, correct FTDI latency control, clean disconnect while attached, and fault injection for URB errors/reset.
