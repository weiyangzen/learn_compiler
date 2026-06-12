# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bcdc.c

## Purpose
`bcdc.c` implements the Broadcom CDC/BCDC protocol layer used by brcmfmac SDIO and USB transports. It handles dongle control commands, data packet header push/pull, firmware signaling integration, flow block notifications, TX completion, protocol callback installation, and detach cleanup.

## Important APIs/Data Structures
- Public APIs include `drvr_to_fws()`, `brcmf_proto_bcdc_attach()`, `brcmf_proto_bcdc_detach()`, `brcmf_proto_bcdc_txflowblock()`, and `brcmf_proto_bcdc_txcomplete()`.
- `struct brcmf_proto_bcdc_dcmd` is the little-endian dongle command header containing command, length, flags, and firmware status.
- `struct brcmf_proto_bcdc_header` is the 4-byte data header containing protocol version, checksum flags, priority, interface index, and data offset.
- `struct brcmf_bcdc` stores request ID, control header/buffer storage, current dcmd message, and firmware-signaling state.

## Control Flow
- Control query/set commands call `brcmf_proto_bcdc_msg()` to build and transmit a dcmd, then call `brcmf_proto_bcdc_cmplt()` to receive a matching response by request ID.
- Query commands tolerate a small number of stale response IDs before failing; set commands require the exact current ID.
- TX data path pushes a BCDC header and hands the skb to the bus; queued TX may go through firmware signaling if active.
- RX path validates packet length, interface index, protocol version, checksum flags, priority, and data offset, then strips BCDC and firmware-signal headers before returning the target interface.
- Attach allocates protocol private data, verifies the command buffer follows the dcmd structure in memory, fills `drvr->proto` callbacks, increases header length, and sets bus control message size.

## Dependencies
- Includes `core.h`, `bus.h`, `fwsignal.h`, `debug.h`, `tracepoint.h`, `proto.h`, and `bcdc.h`, plus Broadcom utility/wifi headers.
- Depends on bus callbacks `brcmf_bus_txctl()`, `brcmf_bus_rxctl()`, `brcmf_bus_txdata()`, and firmware-signaling helpers.

## Integration Points
- Selected by `CONFIG_BRCMFMAC_PROTO_BCDC`; SDIO and USB bus options select it.
- Provides protocol callbacks consumed by common brcmfmac core and bus layers.
- Firmware-signaling attach/detach/debugfs paths are mediated through this protocol layer.

## Risks
- Request ID matching is essential; stale or mismatched dcmd responses return `-EINVAL` and can break firmware control paths.
- Header pull must reject bad interface indices and protocol versions to avoid misrouting frames.
- The structure adjacency check assumes `msg` and `buf` layout inside `struct brcmf_bcdc`; reordering fields breaks control messages.
- The source contains a duplicated line in the unexpected-ID error path, so compilation is a necessary signal for this subset.

## Test/Build Signals
- Build with `CONFIG_BRCMFMAC_PROTO_BCDC` via SDIO or USB.
- Runtime tests should cover firmware iovar get/set, data TX/RX on multiple interfaces, checksum-offload flags, firmware signaling active/inactive TX completion, and debugfs creation.
