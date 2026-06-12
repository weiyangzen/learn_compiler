# Research: sources/linux/drivers/gpib/common/gpib_os.c

## Purpose
This file is the Linux-facing GPIB common layer. It registers the `/dev/gpibN` character devices, routes ioctls, tracks per-board and per-file descriptor state, manages status/event queues, exposes driver registration helpers, and supplies PCI/device-path matching helpers for hardware drivers.

## Important APIs/Data Structures
Important exported APIs include `gpib_register_driver`, `gpib_unregister_driver`, `gpib_request_pseudo_irq`, `gpib_free_pseudo_irq`, `push_gpib_event`, `gpib_match_device_path`, `gpib_pci_get_device`, and `gpib_pci_get_subsys`. The global `board_array[GPIB_MAX_NUM_BOARDS]` holds all board slots. Major structures used here are `gpib_board`, `gpib_file_private`, `gpib_descriptor`, `gpib_status_queue`, `gpib_event_queue`, `gpib_interface_list`, and `gpib_board_config`.

## Control Flow
Module init initializes every board slot, registers major `GPIB_CODE`, registers the `gpib_common` class, and creates one device per board. `ibopen` allocates per-file descriptor state, attempts module autoload for a board minor, and pins the provider module if an interface is already selected. `ibclose` releases open devices, autospoll state, mutex ownership, provider module refs, and file-private memory.

`ibioctl` is the main dispatcher. It handles board type and online state first, ensures a driver module reference when needed, allows configuration ioctls before online state, rejects online-only commands when the board is offline, and requires the caller to hold the user mutex for privileged bus operations such as read, write, command, serial poll, interface clear, and remote enable. Long I/O paths release `big_gpib_mutex` before calling `read_ioctl`, `write_ioctl`, or `command_ioctl`.

Serial polling is implemented through setup/read/cleanup command sequences and a per-device status byte queue. Events are stored in a bounded event queue and surfaced through `IBEVENT`. Timers implement operation timeouts and pseudo IRQ polling.

## Dependencies
This file depends on `ibsys.h`, `gpibP.h`, Linux character-device APIs, timers, wait queues, lists, PCI helpers, device class creation, user copy helpers, module refcounting, and functions implemented in `iblib.c` such as `ibonl`, `ibwait`, `ibcmd`, `ibrd`, and `ibwrt`.

## Integration Points
Board drivers register `gpib_interface` entries into `registered_drivers`; users select one with `CFCBOARDTYPE`, configure resources, and call `IBONL` to attach it. Hardware drivers push events and use pseudo IRQ support. PCI drivers reuse the selection helpers to honor bus, slot, and device-path filters.

## Risks
There are visible duplicated statements in this file, including a duplicated `return device`, duplicated `static int set_local_ppoll_mode_ioctl` line, duplicated `status |= EVENT`, and duplicated `gpib_deallocate_board(board)` in the offline path. Some may be harmless or compile-breaking depending on surrounding context, but they are strong review signals. Error paths in `open_dev_ioctl` can leave a descriptor allocated if incrementing the open-device count fails. Locking is complex because `ibwait` and long I/O intentionally release `big_gpib_mutex`, so descriptor busy counts are critical for lifetime safety.

## Test/Build Signals
Build signals include successful compilation of the ioctl switch, file operations table, exported symbols, and class/device registration. Runtime signals include creating `/dev/gpibN`, selecting a driver by name, online/offline attach cycles, serial poll queue behavior, event queue overflow behavior, pseudo IRQ timer operation, and correct module refcounts on open/close.
