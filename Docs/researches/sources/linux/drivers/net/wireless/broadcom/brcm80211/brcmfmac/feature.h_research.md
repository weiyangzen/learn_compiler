# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.h

## Purpose
Defines the brcmfmac feature and quirk identifiers plus query/attach APIs.

## Important APIs/data structures
`BRCMF_FEAT_LIST` expands into `enum brcmf_feat_id`, covering MBSS, MCHAN, PNO, WOWL, P2P, RSDB, TDLS, scan random MAC, WOWL subfeatures, MFP, GSCAN, firmware supplicant, monitor formats, 802.11h, SAE, firmware authenticator, OBSS dump, scan v2, PMKID versions, and SAE_EXT. `BRCMF_QUIRK_LIST` expands into `enum brcmf_feat_quirk` for AUTO_AUTH and NEED_MPC. APIs are `brcmf_feat_attach`, `brcmf_feat_debugfs_create`, `brcmf_feat_is_enabled`, and `brcmf_feat_is_quirk_enabled`.

## Control flow
Consumers use feature IDs as bitmap positions in `brcmf_pub->feat_flags` and quirks in `chip_quirks`. The list macros provide synchronized string-table and enum generation in `feature.c`.

## Dependencies
Requires `struct brcmf_pub` and `struct brcmf_if` declarations from included users. Feature bits rely on Linux `BIT()` conventions.

## Integration points
Queried by cfg80211, scan, P2P, monitor RX, WOWL, auth, and firmware-control code to gate optional behavior.

## Risks
Enum ordering is ABI-like inside the driver because bits are stored as `u32`; adding more than 32 features would require storage changes. Reordering breaks persisted masks or module parameter expectations.

## Test/build signals
Compile tests ensure macro expansions stay consistent. Runtime debugfs output should enumerate enabled features and quirks correctly.
