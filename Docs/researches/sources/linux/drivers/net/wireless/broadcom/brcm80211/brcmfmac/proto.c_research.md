# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/proto.c

## Purpose
`proto.c` selects and attaches the brcmfmac host/firmware protocol implementation for a device. It bridges the bus layer's `proto_type` to either BCDC or MSGBUF protocol operations and validates that required callbacks are installed.

## Important APIs/Data Structures
- `brcmf_proto_attach(struct brcmf_pub *drvr)` allocates `struct brcmf_proto`, stores it in `drvr->proto`, dispatches to `brcmf_proto_bcdc_attach()` or `brcmf_proto_msgbuf_attach()`, and checks mandatory handlers.
- `brcmf_proto_detach(struct brcmf_pub *drvr)` dispatches to the matching detach routine and frees `drvr->proto`.
- The key data structure is the callback table declared in `proto.h`.

## Control Flow
Attach begins with atomic allocation of the callback table. If `drvr->bus_if->proto_type` is `BRCMF_PROTO_BCDC`, BCDC installs callbacks; if it is `BRCMF_PROTO_MSGBUF`, MSGBUF installs callbacks. Unknown protocol types or missing mandatory callbacks go to a common failure path that frees the table and returns `-ENOMEM`.

Detach checks `drvr->proto`, calls the protocol-specific cleanup for the bus protocol type, frees the table, and clears the pointer.

## Dependencies
This file depends on Linux slab/netdevice types, Broadcom Wi-Fi helpers, and internal `core.h`, `bus.h`, `debug.h`, `proto.h`, `bcdc.h`, and `msgbuf.h`.

## Integration Points
- Called by common brcmfmac attach logic after bus setup has chosen `bus_if->proto_type`.
- Used by SDIO-like transports for BCDC and PCIe-like transports for MSGBUF.
- Populates the callback table consumed by inline wrappers in `proto.h`.

## Risks
- The failure path always returns `-ENOMEM`, even for unsupported protocol or incomplete callback installation; this can obscure root cause.
- Optional callbacks are not checked here, so inline wrappers that guard optional operations must remain aligned with protocol implementations.
- Allocation uses `GFP_ATOMIC`, which avoids sleeping but can fail under memory pressure.

## Test/Build Signals
Build verifies BCDC/MSGBUF attach symbols and `struct brcmf_proto` callback fields. Runtime attach success requires protocol-specific attach to install required handlers: transmit queueing, header pull, query/set dcmd, address mode, peer management, TDLS peer add, and debugfs creation.
