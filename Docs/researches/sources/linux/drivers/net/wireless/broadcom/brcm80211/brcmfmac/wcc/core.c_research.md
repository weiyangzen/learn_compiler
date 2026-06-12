# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/core.c

## Purpose
This file defines the WCC firmware-vendor operations for brcmfmac. It supplies vendor-specific behavior for SAE password programming and firmware event-handler allocation.

## Important APIs/Data Structures
`brcmf_wcc_set_sae_pwd()` calls `brcmf_set_wsec()` with `BRCMF_WSEC_PASSPHRASE`. `brcmf_wcc_alloc_fweh_info()` allocates `struct brcmf_fweh_info` with flexible `evt_handler` space for `BRCMF_WCC_E_LAST` events and assigns it to `drvr->fweh`. `brcmf_wcc_ops` is the exported `struct brcmf_fwvid_ops` table.

## Control Flow
Consumers call into the operation table through firmware-vendor dispatch. The SAE path is a direct pass-through from cfg80211 crypto settings to the generic brcmf security helper. The event path allocates event-handler storage and records the number of supported event codes.

## Dependencies
It depends on brcmfmac core bus, firmware-vendor, and cfg80211 internal headers. Allocation uses the local `kzalloc_flex()` helper convention and error returns from Linux errno.

## Integration Points
`module.c` registers `brcmf_wcc_ops` for `BRCMF_FWVENDOR_WCC`. USB device IDs in `usb.c` select WCC as the firmware vendor through `driver_info`, so this operation table can govern WCC-specific behavior after bus setup.

## Risks
The event limit constant must match firmware event-code expectations; too small an allocation would drop handlers or allow out-of-range assumptions elsewhere. SAE password handling forwards raw password bytes and length, so callers must ensure cfg80211 settings are initialized and lifetime-safe.

## Test/Build Signals
Build should verify `brcmf_wcc_ops` matches `struct brcmf_fwvid_ops`. Runtime signals include successful WCC module registration, event handler allocation during attach, and WPA3/SAE association paths using the WCC password operation.
