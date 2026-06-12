# Research: sources/linux/drivers/usb/host/xhci-debugfs.h

## Purpose

This header defines register offsets, helper structs, and public function declarations for xHCI debugfs support. It also supplies no-op inline stubs when `CONFIG_DEBUG_FS` is disabled.

## Important APIs and data structures

- Register-offset constants cover xHCI capability registers, operational registers, runtime interrupter-0 registers, USB legacy extended capability registers, supported-protocol capability registers, and DbC extended capability registers.
- `dump_register(nm)` builds `struct debugfs_reg32` entries from the offset constants.
- `struct xhci_regset` tracks one named debugfs regset and links it into `xhci->regset_list` for cleanup.
- `struct xhci_file_map` associates a debugfs filename with a seq_file show callback.
- `struct xhci_ep_priv` stores per-endpoint debugfs state, including selected stream info and ring pointer.
- `struct xhci_slot_priv` stores per-slot debugfs state and per-endpoint private pointers.
- Public APIs declare root/controller/slot/endpoint/stream debugfs lifecycle functions, with inline stubs when debugfs is not configured.

## Control flow

The header does not execute logic directly. It controls build-time behavior through `#ifdef CONFIG_DEBUG_FS`: real functions are declared when debugfs is enabled; otherwise all debugfs hooks compile to empty inline functions. The implementation uses the offset constants to build debugfs regset arrays and the private structs as `inode->i_private`/seq_file private data.

## Dependencies

The header includes `<linux/debugfs.h>` and assumes xHCI core types are visible to users including this header, especially `struct xhci_hcd`, `struct xhci_virt_device`, `struct xhci_stream_info`, and `struct xhci_ring`.

## Integration points

`xhci-mem.c` and broader xHCI core paths can call these APIs without conditional compilation because the header provides disabled stubs. `xhci-debugfs.c` owns the real implementation. The private structs are stored in `struct xhci_virt_device::debugfs_private` and endpoint debugfs directories.

## Risks

Register offsets must match the hardware register layout and the chosen base address for each regset. The `DEBUGFS_NAMELEN` limit constrains generated names. Since stubs silently remove all behavior when debugfs is disabled, callers must not depend on debugfs side effects for functional correctness.

## Test/build signals

Build twice: once with `CONFIG_DEBUG_FS=y` to validate declarations against `xhci-debugfs.c`, and once with `CONFIG_DEBUG_FS=n` to validate stub call sites. Runtime signal with debugfs enabled is creation and cleanup of controller, slot, endpoint, stream, port, and bandwidth files.
