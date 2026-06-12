# Research: sources/linux/net/nfc/nfc.h

## Purpose
This local header defines private NFC subsystem interfaces shared by NFC core, sockets, LLCP, generic netlink, and raw socket implementation files. It is the internal coordination point for protocol registration, device lookup, netlink events, LLCP lifecycle, and raw socket state.

## Important APIs and Data Structures
- `struct nfc_protocol` describes an AF_NFC protocol implementation with protocol id, `struct proto`, module owner, and socket `create` callback.
- `struct nfc_rawsock` extends `struct sock` with NFC device reference, target index, TX work item, and a scheduling flag.
- `struct nfc_sock_list` provides an hlist plus rwlock for global socket lists.
- Inline helpers cover rawsock casting, NFC device class iteration, and `nfc_put_device()`.
- Function declarations cover LLCP lifecycle/data paths, rawsock init/exit, AF_NFC protocol registration, generic netlink init/events, firmware download, polling, DEP links, target activation, data exchange, and secure-element enable/disable.

## Control Flow
The header itself has no executable flow, but it defines the subsystem call graph. Core initialization can call `af_nfc_init()`, `rawsock_init()`, `nfc_llcp_init()`, and `nfc_genl_init()`. Device operations flow from netlink or sockets into core helpers like `nfc_start_poll()`, `nfc_activate_target()`, and `nfc_data_exchange()`, while core state changes flow back out through `nfc_genl_*` event functions and LLCP callbacks.

## Dependencies
It includes public NFC networking definitions from `<net/nfc/nfc.h>` and socket definitions from `<net/sock.h>`. It forward-declares LLCP SDP TLVs and relies on NFC public structures such as `struct nfc_dev`, `struct nfc_target`, `struct nfc_genl_data`, and callback typedefs.

## Integration Points
Every listed NFC implementation file depends on this header for private contracts: `netlink.c` uses the genl declarations and device iteration helpers, `rawsock.c` uses `struct nfc_rawsock` and core exchange APIs, and AF_NFC/core files use protocol registration and subsystem init/exit prototypes. The declarations bridge kernel-internal code and public UAPI-facing generic netlink/socket layers.

## Risks
Because this is a shared private header, changing structure layout or function signatures affects multiple NFC modules at once. `struct nfc_rawsock` embeds `struct sock`, so allocation sizes in protocol registration must stay aligned with socket casting macros. Device reference semantics are expressed only by convention around `nfc_get_device()` and `nfc_put_device()`, so implementations must be careful about lifetime.

## Test and Build Signals
The primary signal is successful compilation of the NFC subsystem after any signature or structure changes. Behavioral confidence comes from exercising generic netlink commands, AF_NFC raw/seqpacket sockets, LLCP registration, and device add/remove paths that share these declarations.
