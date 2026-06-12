# Research: sources/linux/net/nfc/hci/llc.h

## Purpose

`llc.h` is the private header for NFC HCI LLC engines. It defines the engine operations table, registered-engine metadata, per-instance wrapper, shared accessor/registration prototypes, and conditional SHDLC registration glue.

## Important APIs and Data Structures

- `struct nfc_llc_ops` defines engine callbacks for `init`, `deinit`, `start`, `stop`, `rcv_from_drv`, and `xmit_from_hci`.
- `struct nfc_llc_engine` stores an engine name, ops pointer, and list node.
- `struct nfc_llc` stores engine private data, ops, and receive headroom/tailroom.
- Prototypes include `nfc_llc_get_data()`, `nfc_llc_register()`, `nfc_llc_nop_register()`, and `nfc_llc_shdlc_register()`.

## Control Flow

The manager creates an `nfc_llc` instance after resolving a registered engine. Engine implementations return private data from `init`; later manager calls retrieve it through `nfc_llc_get_data()` and dispatch through `nfc_llc_ops`.

## Dependencies

The header depends on HCI callback types from `<net/nfc/hci.h>`, public LLC names from `<net/nfc/llc.h>`, sk_buff declarations, and `CONFIG_NFC_SHDLC` for optional engine support.

## Integration Points

It is shared by `llc.c`, `llc_nop.c`, and `llc_shdlc.c`. It is the private contract between the LLC manager and its engines.

## Risks

The ops table assumes every callback is present; missing entries would cause null dereferences. Conditional SHDLC registration returns success when disabled, so callers must rely on name lookup later to detect unavailable SHDLC allocation.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_NFC_SHDLC`. Runtime signals include valid engine private data retrieval, correct rx headroom/tailroom reporting, and no null callback invocation during manager delegation.
