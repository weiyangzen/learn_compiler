# Research: sources/linux/net/nfc/hci/llc.c

## Purpose

`llc.c` is the NFC HCI Link Layer Control engine manager. It registers available LLC implementations, selects an engine by name, allocates per-device LLC state, and forwards start/stop/receive/transmit calls to the selected engine.

## Important APIs and Data Structures

- Lifecycle APIs: `nfc_llc_init()`, `nfc_llc_exit()`, `nfc_llc_register()`, `nfc_llc_allocate()`, and `nfc_llc_free()`.
- Operational APIs: `nfc_llc_start()`, `nfc_llc_stop()`, `nfc_llc_rcv_from_drv()`, `nfc_llc_xmit_from_hci()`, and `nfc_llc_get_data()`.
- `llc_engines` is the global list of registered `struct nfc_llc_engine` entries.
- Engine and instance layouts are declared in `llc.h`.

## Control Flow

Initialization registers the passthrough `nop` engine and, when configured, the SHDLC engine. Allocation resolves the requested engine name, creates a `struct nfc_llc`, and invokes the engine `init` callback with HCI/device callbacks and headroom/tailroom parameters. Runtime calls simply delegate to the selected `nfc_llc_ops` table.

## Dependencies

The manager depends on local `llc.h`, public `<net/nfc/llc.h>` constants, list handling, memory allocation, and the engine registration functions supplied by `llc_nop.c` and `llc_shdlc.c`.

## Integration Points

`core.c` allocates an LLC instance inside `nfc_hci_allocate_device()` and uses it to start/stop the link, transmit HCI frames, and receive frames from drivers. Engine callbacks connect lower driver xmit and upper HCI receive/error paths.

## Risks

The global engine list is not protected by a lock, relying on init-time registration and teardown ordering. Duplicate engine names are not rejected. A failed second engine registration triggers full manager exit and deletes already-registered engines.

## Test and Build Signals

Build signals include correct conditional SHDLC registration and exported start/stop symbols. Runtime signals include successful allocation by `LLC_NOP_NAME` and `LLC_SHDLC_NAME` when enabled, clean cleanup after engine init failure, and correct forwarding of receive/transmit calls to the selected engine.
