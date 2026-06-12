# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/p2p.h

## Purpose

`p2p.h` defines the public state and function interface for brcmfmac P2P support. It describes the P2P BSS slots, status bits, action-frame search state, and driver-facing entry points used by cfg80211 and firmware event handling.

## Important APIs/Data Structures

- `enum p2p_bss_type` identifies primary, P2P device, first connection, optional second connection, and max BSS slots.
- `struct p2p_bss` stores each slot's `brcmf_cfg80211_vif` pointer and private data.
- `enum brcmf_p2p_status` defines bit positions for enabled discovery, discover listen, action-frame TX, action-frame search, GO negotiation, waiting for next action frame, and finding common channel.
- `struct afx_hdl` stores action-frame peer/channel search state, destination addresses, listen channel, retry state, work item, and completion.
- `struct brcmf_p2p_info` owns the cfg pointer, BSS slots, device/interface MAC addresses, status bitmap, remain-on-channel cookie, action-frame state, completions, and whether the P2P device is dynamic.
- Function prototypes cover attach/detach, vif add/delete/change, P2P device start/stop, scan prep, remain-on-channel, listen completion, action-frame RX/TX complete/send, common-channel scanning, P2P probe request notification, and interface removal.

## Control Flow

The header defines the state machine contract used by `p2p.c`. Attach initializes `brcmf_p2p_info`; scan and remain-on-channel paths update status bits and completions; action-frame paths use `afx_hdl` and P2P status bits; virtual-interface lifecycle functions update `bss_idx`; detach tears state back down.

## Dependencies

The header depends on cfg80211 types (`wiphy`, `wireless_dev`, `cfg80211_scan_request`, `cfg80211_mgmt_tx_params`, `cfg80211_rx_info`), Linux work/completion primitives through included users, and brcmfmac core/cfg80211 types such as `brcmf_if` and `brcmf_cfg80211_info`.

## Integration Points

Cfg80211 operation tables call these functions to implement P2P user requests. Firmware event dispatch calls the notification functions for listen completion, action RX/TX, and probe requests. Interface management code calls `brcmf_p2p_ifp_removed` when firmware removes a P2P device interface. The P2P state embedded in `brcmf_cfg80211_info` is the shared object across these paths.

## Risks

The enum values and array size must stay aligned because `bss_idx` is indexed directly with `enum p2p_bss_type`. Status bit values are used with Linux bit operations and must remain stable relative to implementation logic. Since the header exposes internal state structures, implementation changes can affect multiple callers if fields are accessed directly outside `p2p.c`.

## Test/Build Signals

Compile signals include cfg80211 type visibility and matching prototypes with `p2p.c`. Runtime signals include stable P2P state transitions across scan, listen, action-frame, vif creation/deletion, and detach paths. Tests should verify that status bits clear after completion or cancellation and that BSS slots are nulled when interfaces are removed.
