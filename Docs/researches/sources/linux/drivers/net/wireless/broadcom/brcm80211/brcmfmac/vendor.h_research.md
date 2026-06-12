# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/vendor.h

## Purpose
This header defines the Broadcom nl80211 vendor command ABI used by `vendor.c`. It names the OUI, command IDs, netlink attributes, and raw dongle-command header structure.

## Important APIs/Data Structures
`BROADCOM_OUI` is the vendor ID used in cfg80211 registration. `enum brcmf_vndr_cmds` currently exposes `BRCMF_VNDR_CMDS_DCMD`. `enum brcmf_nlattrs` defines reply attributes for payload length and data. `struct brcmf_vndr_dcmd_hdr` carries firmware command ID, expected return length, payload offset, set/get mode, and a magic field. The header exports `brcmf_vendor_cmds[]`.

## Control Flow
There is no runtime flow in this file. The declarations drive parsing and reply construction in `vendor.c`.

## Dependencies
The header depends on cfg80211's `struct wiphy_vendor_command` through its external declaration consumer. It is tied to brcmfmac firmware command semantics because `cmd`, `len`, `offset`, and `set` are interpreted by `brcmf_fil_cmd_data_get/set()`.

## Integration Points
The header forms part of the userspace-facing vendor ABI. It integrates cfg80211 vendor command registration with Broadcom firmware command transport.

## Risks
Changing enum values or structure layout can break userspace tools. The `magic` field is documented as verification data, but the current handler does not enforce it. Attribute numbering must remain stable for vendor replies.

## Test/Build Signals
Compile-time signals come from `vendor.c` and cfg80211 registration. ABI validation requires userspace nl80211 vendor command tests that encode `brcmf_vndr_dcmd_hdr` and decode `BRCMF_NLATTR_LEN`/`BRCMF_NLATTR_DATA`.
