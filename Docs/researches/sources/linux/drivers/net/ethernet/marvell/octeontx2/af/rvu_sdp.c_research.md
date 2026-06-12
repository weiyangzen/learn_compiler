# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_sdp.c

## Purpose

This file detects and tracks SDP PFs/VFs for the RVU Admin Function and serves mailbox requests for SDP channel information. SDP functions are special PCI functions with dedicated NIX channels, so AF code needs a way to identify them and pass channel/ring metadata between firmware, SDP PFs, and other RVU logic.

## Important APIs/Data Structures

- `sdp_pf_num[MAX_SDP]` stores up to two detected SDP PF numbers, initialized to `-1`.
- `is_sdp_pfvf()`, `is_sdp_pf()`, and `is_sdp_vf()` classify a `pcifunc` as an SDP PF/VF.
- `rvu_sdp_init()` populates SDP PF metadata either from firmware channel data or by scanning PCI devices with SDP PF device ID `0xA0F6`.
- `rvu_mbox_handler_set_sdp_chan_info()` stores `struct sdp_node_info` supplied by an SDP PF.
- `rvu_mbox_handler_get_sdp_chan_info()` returns static or programmable SDP channel ranges.

## Control Flow

During AF initialization, `rvu_sdp_init()` first prefers firmware-provided channel data. If `rvu->fwdata->channel_data.valid` is set, PF 0 is treated as the SDP PF and receives the firmware `sdp_info` pointer. Otherwise, the function walks PCI devices matching the Cavium SDP PF ID, derives the RVU PF number from `pdev->bus->number - 1`, allocates `struct sdp_node_info` storage with device-managed memory, and stores it in the corresponding PF/VF structure.

Mailbox control flow is simple: `set_sdp_chan_info` copies the requester-provided `sdp_node_info` into the PF/VF structure and logs summary fields; `get_sdp_chan_info` checks `hw->cap.programmable_chans` and returns either the legacy fixed SDP channel constants or the hardware-programmed base plus the NIX channel count from `NIX_AF_CONST1`.

## Dependencies

- Uses PCI scanning through `pci_get_device()` and `pci_dev_put()`.
- Relies on RVU helpers such as `rvu_get_pf()`, `rvu_get_pfvf()`, `rvu_get_blkaddr()`, and `rvu_read64()`.
- Depends on AF hardware capability state in `struct rvu_hwinfo` and firmware channel data in `rvu->fwdata`.

## Integration Points

- Other AF paths call the SDP classifier helpers to distinguish SDP PF/VF functions from normal networking PF/VFs.
- SDP PF drivers can provide channel metadata through `set_sdp_chan_info`.
- NIX channel configuration consumers use `get_sdp_chan_info` to discover the SDP channel base and count.

## Risks

- The fallback PF derivation from PCI bus number is hardware/topology-specific and would be fragile on an unexpected enumeration layout.
- `sdp_pf_num` is file-global state, so it assumes one coherent AF hardware instance in the relevant environment.
- `set_sdp_chan_info` assumes `pfvf->sdp_info` is already valid; a missed initialization path would make the copy unsafe.
- Firmware and PCI-discovery paths assign ownership differently: firmware data points into firmware-owned data while fallback uses devm allocation.

## Test/Build Signals

- Build signal: AF code must resolve SDP mailbox message structures and helper declarations from included RVU headers.
- Runtime signal: AF logs detected SDP PF numbers or firmware data use, and `get_sdp_chan_info` returns nonzero channel counts.
- Failure signal: SDP PF/VF classification returning false for real SDP functions or null `sdp_info` during mailbox handling indicates initialization/order problems.
