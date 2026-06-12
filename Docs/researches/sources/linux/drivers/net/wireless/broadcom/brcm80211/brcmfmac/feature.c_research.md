# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.c

## Purpose
Detects firmware features and chip quirks, stores them in `brcmf_pub`, and exposes feature state through debugfs.

## Important APIs/data structures
`brcmf_feat_attach` is the main detector. `brcmf_feat_is_enabled` and `brcmf_feat_is_quirk_enabled` query bitmaps. `brcmf_feat_debugfs_create` adds `features` and `fwcap` debugfs files. Mapping tables connect firmware capability strings, known firmware version IDs, and WLC version thresholds to `enum brcmf_feat_id` bits.

## Control flow
Attach first reads the firmware `cap` string and maps capabilities such as MBSS/P2P/SAE/monitor. It probes selected iovars while setting `ifp->fwil_fwerr` so unsupported firmware errors are distinguishable. WOWL capabilities are refined through `wowl_cap`. Known chip limitations remove or add feature/quirk bits. WLC and firmware-version overrides add PMKID or monitor-format features. Vendor-specific feature attach runs before the module `feature_disable` mask is applied.

## Dependencies
Uses `fwil` commands, firmware interface structures, chip ids, bus WOWL support, debugfs helpers, `fwvid`, and common settings.

## Integration points
cfg80211, P2P, scan, monitor, WOWL, SAE, firmware supplicant, and flowring paths query feature bits to choose behavior.

## Risks
Feature probing changes firmware state for some iovars and depends on firmware error-code semantics. String capability matching can produce false positives if identifiers are ambiguous. Feature-disable masks can intentionally override detected support.

## Test/build signals
Runtime debugfs `features` and `fwcap` should match firmware behavior. Association, scan, WOWL, monitor, and SAE tests exercise detected bits.
