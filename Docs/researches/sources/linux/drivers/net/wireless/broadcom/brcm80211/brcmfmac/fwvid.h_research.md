# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwvid.h

## Purpose

`fwvid.h` defines the vendor-operation interface used to abstract firmware-family differences inside brcmfmac. It exposes vendor registration and attach/detach functions, then provides small inline wrappers that call optional vendor operations from `drvr->vops`.

## Important APIs/Data Structures

- `struct brcmf_fwvid_ops` contains vendor hooks for feature attachment, SAE password setting, firmware-event allocation, event activation, cfg80211 operation selection, and event handler registration.
- `brcmf_fwvid_register_vendor` and `brcmf_fwvid_unregister_vendor` are available to vendor modules.
- `brcmf_fwvid_attach`, `brcmf_fwvid_detach`, and `brcmf_fwvid_vendor_name` are used by core driver code.
- Inline wrappers include `brcmf_fwvid_feat_attach`, `brcmf_fwvid_set_sae_password`, `brcmf_fwvid_alloc_fweh_info`, `brcmf_fwvid_activate_events`, `brcmf_fwvid_get_cfg80211_ops`, and `brcmf_fwvid_register_event_handlers`.

## Control Flow

Callers first attach the driver to a firmware vendor, which populates `drvr->vops`. Later code calls the inline wrappers. Required or strongly expected hooks return errors when unavailable, such as `-EIO` for missing vops in `alloc_fweh_info` and `-EOPNOTSUPP` for unsupported SAE password or event activation hooks. Optional hooks simply return when absent.

## Dependencies

The header includes `firmware.h` for the firmware vendor enum and `cfg80211.h` for cfg80211 crypto and driver types. It refers to `struct brcmf_pub`, `struct brcmf_if`, `struct module`, and `struct cfg80211_crypto_settings`.

## Integration Points

This header is used by core attach paths, cfg80211 setup, firmware event setup, security configuration, and vendor-specific modules. The inline wrappers centralize null checks and make higher-level code independent of vendor module details.

## Risks

The wrappers assume `ifp->drvr` and, in some cases, `drvr->vops` are valid. `brcmf_fwvid_feat_attach` dereferences `vops` without a null check, so attach ordering must guarantee a vendor has been selected before feature attachment. Adding a new vendor hook requires synchronized updates to vendor vops providers and any register-time validation in `fwvid.c`.

## Test/Build Signals

Compile coverage should include all vendor providers and both built-in/module configurations. Runtime signals include successful firmware-event allocation, event activation, cfg80211 operations registration, SAE-password handling on vendors that support it, and graceful `-EOPNOTSUPP` behavior for optional unsupported hooks.
