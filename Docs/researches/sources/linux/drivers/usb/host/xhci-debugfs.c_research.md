# Research: sources/linux/drivers/usb/host/xhci-debugfs.c

## Purpose

This file implements the xHCI debugfs tree. It exposes register sets, command/event/endpoint rings, device contexts, port status/control views, stream-ring selection, and roothub port bandwidth queries for debugging a running xHCI controller.

## Important APIs and data structures

- Public lifecycle APIs: `xhci_debugfs_create_root()`, `xhci_debugfs_remove_root()`, `xhci_debugfs_init()`, and `xhci_debugfs_exit()`.
- Per-device APIs: `xhci_debugfs_create_slot()`, `xhci_debugfs_remove_slot()`, `xhci_debugfs_create_endpoint()`, `xhci_debugfs_remove_endpoint()`, and `xhci_debugfs_create_stream_files()`.
- Register tables: `xhci_cap_regs`, `xhci_op_regs`, `xhci_runtime_regs`, `xhci_extcap_legsup`, `xhci_extcap_protocol`, and `xhci_extcap_dbc`.
- Private debugfs state from `xhci-debugfs.h`: `struct xhci_regset`, `struct xhci_file_map`, `struct xhci_ep_priv`, and `struct xhci_slot_priv`.
- File operations cover ring reads, context reads, port `portsc` read/write, `portli` read, stream ID selection, stream context array dumping, and bandwidth context reads.

## Control flow

`xhci_debugfs_create_root()` creates the global `xhci` directory under `usb_debug_root`. Per controller, `xhci_debugfs_init()` creates a device-named directory, initializes `xhci->regset_list`, adds capability, operational, runtime, and known extended-capability register sets, creates command and event ring directories, creates a `devices` directory, creates per-port directories, and creates a `port_bandwidth` directory.

Slot creation allocates `struct xhci_slot_priv`, creates a slot directory, stores it in `dev->debugfs_private`, exposes endpoint zero ring files, and emits context files. Endpoint creation allocates `struct xhci_ep_priv`, points it at the endpoint ring, and creates ring files. Stream file creation binds stream metadata, defaults to stream ID 1, and allows userspace to write a new stream ID to switch the ring displayed by the existing ring files.

Register files rely on `debugfs_create_regset32()`. Ring files show enqueue DMA, dequeue DMA, cycle state, and decoded TRBs. Port `portsc` writes accept `compliance` to request compliance mode when valid. Bandwidth files runtime-resume the controller, allocate a port bandwidth context, issue `xhci_get_port_bandwidth()`, and print per-port availability for SS, HS, or FS speed.

## Dependencies

The file depends on `xhci.h`, `xhci-debugfs.h`, debugfs, seq_file, user-copy helpers, runtime PM, and xHCI decode helpers such as `xhci_decode_trb()`, `xhci_decode_slot_context()`, `xhci_decode_ep_context()`, and `xhci_decode_portsc()`. It also uses `xhci_find_next_ext_cap()` and bandwidth helpers from xHCI core memory/command paths.

## Integration points

This is called from xHCI controller initialization and teardown. Device and endpoint debugfs nodes are tied to xHCI virtual-device and endpoint allocation paths. Port debugfs entries interact with live PORTSC/PORTLI MMIO, so they integrate with hub-control behavior. Stream debugfs files integrate with stream allocation in `xhci-mem.c` by reading `struct xhci_stream_info`.

## Risks

Debugfs exposes live internal state without strong lifetime isolation; stale pointers can be a risk if debugfs entries outlive rings, endpoints, or slots. Port writes can change hardware link state and must be guarded by xHCI locks and state checks. Bandwidth reads temporarily runtime-resume the controller and issue commands, so they can fail with `-EIO` or PM errors. Extended protocol register count depends on PSIC fields and must not overrun the static table. In this snapshot, `xhci_debugfs_create_slot()` has duplicated `if (!priv)` text, another build-review signal.

## Test/build signals

Build with `CONFIG_DEBUG_FS` should compile this file; without it, callers use header stubs. Runtime signals include `/sys/kernel/debug/usb/xhci/<controller>/` entries for `reg-*`, `command-ring`, `event-ring`, `devices`, `ports`, and `port_bandwidth`. Device enumeration should add slot and endpoint directories, stream allocation should add `stream_id` and `stream_context_array`, and controller teardown should remove debugfs nodes and free all tracked regsets.
