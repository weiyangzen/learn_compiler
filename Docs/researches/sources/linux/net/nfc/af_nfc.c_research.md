# Research: sources/linux/net/nfc/af_nfc.c

## Purpose
`af_nfc.c` registers the PF_NFC socket family and dispatches NFC socket creation to per-protocol socket implementations.

## Important APIs/data structures
- `proto_tab[NFC_SOCKPROTO_MAX]` maps NFC socket protocol IDs to `struct nfc_protocol` implementations.
- `nfc_sock_create()` validates namespace and protocol, pins the owning module, and calls the registered protocol create callback.
- `nfc_proto_register()` registers a protocol's `struct proto` and installs the protocol in `proto_tab`.
- `nfc_proto_unregister()` removes a protocol and unregisters its proto.
- `af_nfc_init()` and `af_nfc_exit()` register and unregister PF_NFC with the socket core.

## Control flow
At NFC core init, `af_nfc_init()` calls `sock_register()`. PF_NFC socket creation rejects non-init-net callers, validates the protocol number, looks up the protocol under `proto_tab_lock`, pins the owner module, calls the protocol-specific create function, and drops the module reference. Protocol modules register by first calling `proto_register()`, then installing the table entry under write lock.

## Dependencies
This file depends on NFC UAPI constants from `<linux/nfc.h>`, module ownership, core socket APIs, and the internal NFC header for `struct nfc_protocol`.

## Integration points
`core.c` calls `af_nfc_init()` and `af_nfc_exit()`. NFC raw socket and LLCP socket implementations register their protocol handlers through `nfc_proto_register()`.

## Risks
PF_NFC is restricted to `init_net`; namespace support would require explicit design. Protocol registration must unwind `proto_register()` on table conflicts. Socket creation briefly pins the module but depends on protocol callbacks being safe after lookup under read lock.

## Test/build signals
Runtime signals include PF_NFC registration, protocol registration conflict returning `-EBUSY`, invalid protocol returning `-EINVAL`, unsupported protocol returning `-EPROTONOSUPPORT`, and raw/LLCP socket creation reaching their protocol callbacks.
