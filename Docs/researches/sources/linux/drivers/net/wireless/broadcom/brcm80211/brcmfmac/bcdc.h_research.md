# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcdc.h

## Purpose
`bcdc.h` declares the brcmfmac BCDC protocol interface used by bus and core code when the BCDC firmware protocol is selected.

## Important APIs/Data Structures
- Declares `brcmf_proto_bcdc_attach()` and `brcmf_proto_bcdc_detach()`.
- Declares bus-facing flow and completion callbacks `brcmf_proto_bcdc_txflowblock()` and `brcmf_proto_bcdc_txcomplete()`.
- Declares `drvr_to_fws()` to retrieve firmware-signaling state from a driver instance.

## Control Flow
- No runtime logic exists in this header.
- It exposes the protocol lifecycle and bus callback functions implemented in `bcdc.c`.

## Dependencies
- Uses forward-declared or included `struct brcmf_pub`, `struct brcmf_fws_info`, `struct device`, and `struct sk_buff` types from including contexts.
- BCDC implementation depends on the bus and firmware-signaling layers.

## Integration Points
- Included by `bcdc.c` and bus code that reports flow blocking or TX completion.
- Selected when SDIO/USB builds include BCDC support.

## Risks
- Prototype mismatch affects bus/protocol integration.
- `drvr_to_fws()` exposes protocol-private state; callers must only use it when BCDC is active.

## Test/Build Signals
- Compile SDIO/USB brcmfmac configurations with BCDC selected.
- Runtime validation is successful protocol attach and bus TX completion callbacks.
