# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/vendor.c

## Purpose
This file implements brcmfmac cfg80211 vendor command support for raw dongle commands. It exposes a Broadcom OUI vendor subcommand that forwards userspace requests to firmware command get/set helpers and returns firmware data through nl80211 vendor replies.

## Important APIs/Data Structures
The main handler is `brcmf_cfg80211_vndr_cmds_dcmd_handler()`. It parses `struct brcmf_vndr_dcmd_hdr`, finds the `brcmf_if` through `struct brcmf_cfg80211_vif`, allocates a temporary buffer with `vzalloc()`, and calls `brcmf_fil_cmd_data_set()` or `brcmf_fil_cmd_data_get()`. `brcmf_vendor_cmds[]` registers the command with `BROADCOM_OUI`, `BRCMF_VNDR_CMDS_DCMD`, raw data policy, and `WIPHY_VENDOR_CMD_NEED_WDEV | WIPHY_VENDOR_CMD_NEED_NETDEV`.

## Control Flow
The handler validates that the input contains a full command header, verifies the payload offset, clamps input and return lengths to `BRCMF_DCMD_MAXLEN`, copies payload data, executes the firmware command, and then emits one or more vendor reply SKBs. Reply chunking caps each message at roughly one page minus header slack and uses `BRCMF_NLATTR_DATA` plus `BRCMF_NLATTR_LEN`.

## Dependencies
It depends on cfg80211 vendor command APIs, netlink attributes, brcmf cfg80211 VIF state, firmware-interface helpers from `fwil.h`, and constants/types from `vendor.h` and `fwil_types.h`.

## Integration Points
The `brcmf_vendor_cmds` table is consumed by brcmfmac cfg80211 registration so userspace can issue Broadcom-specific firmware commands through nl80211. The command handler bridges cfg80211's `wiphy`/`wireless_dev` context to the brcmf firmware command path.

## Risks
The command path accepts raw userspace payloads, so offset and length validation are important. The header has a `magic` field but this implementation does not validate it. Reply chunking must preserve buffer pointer arithmetic and netlink allocation failures. Set commands pass `ret_len` as the firmware buffer length even though payload length may differ, so semantic changes here require firmware command knowledge.

## Test/Build Signals
Build coverage comes from brcmfmac cfg80211 vendor command registration. Runtime validation should exercise short headers, bad offsets, oversized buffers, get and set commands, multi-chunk replies, and netlink allocation/attribute failures.
