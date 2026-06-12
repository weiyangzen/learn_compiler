# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/btcoex.h

## Purpose
`btcoex.h` declares the brcmfmac Bluetooth coexistence API used by cfg80211/core code to initialize, tear down, and change coexistence mode around critical protocol activity.

## Important APIs/Data Structures
- `enum brcmf_btcoex_mode` exposes `BRCMF_BTCOEX_DISABLED` and `BRCMF_BTCOEX_ENABLED`.
- Declares `brcmf_btcoex_attach()`, `brcmf_btcoex_detach()`, and `brcmf_btcoex_set_mode()`.
- Uses `struct brcmf_cfg80211_info` and `struct brcmf_cfg80211_vif` from cfg80211 integration.

## Control Flow
- No runtime logic exists in the header.
- Callers initialize BT coexistence state with attach, invoke set-mode for critical protocol start/end, and release resources with detach.

## Dependencies
- Requires brcmfmac cfg80211 type definitions in consuming contexts.
- Implementation depends on firmware iovar support and cfg80211 critical protocol notifications.

## Integration Points
- Included by `btcoex.c` and cfg80211/core code that triggers the DHCP coexistence workaround.
- Built into the main brcmfmac object.

## Risks
- The mode enum naming can be misread by callers because the implementation treats disabled/enabled as start/end of a temporary coexistence override.
- Prototype mismatch would affect cfg80211 critical protocol integration.

## Test/Build Signals
- Compile brcmfmac core paths that call attach/detach/set-mode.
- Runtime validation is correct start/end behavior during DHCP or other critical protocol windows.
