# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/core.c

## Purpose
This file defines BCA-specific firmware-vendor operations for brcmfmac, tailoring feature flags and firmware event-table allocation for Broadcom AP chipsets.

## Important APIs/Data Structures
The exported object is `brcmf_bca_ops`, a `struct brcmf_fwvid_ops`. Its callbacks are `brcmf_bca_feat_attach` and `brcmf_bca_alloc_fweh_info`. `BRCMF_BCA_E_LAST` sets the BCA firmware event-code table size to 212.

## Control Flow
During feature attach, the BCA callback clears `BRCMF_FEAT_SAE` because SAE support is not confirmed for this vendor family. During firmware event setup, it allocates a flexible `struct brcmf_fweh_info` with space for BCA event handlers, sets `num_event_codes`, and stores it in `drvr->fweh`.

## Dependencies
The file depends on brcmfmac core, bus, firmware-vendor, feature, and event handling definitions. Allocation uses kernel flexible-array helpers.

## Integration Points
`module.c` registers `brcmf_bca_ops` as the operations for `BRCMF_FWVENDOR_BCA` when built as a plugin. When brcmfmac is built-in, the parent Makefile links this object into the main driver for vendor dispatch.

## Risks
Disabling SAE is conservative but may hide support if newer BCA firmware adds it. The event-code table size must match the firmware vendor event namespace; too small a table could reject valid events, while too large wastes memory. Allocation failure prevents event handling setup.

## Test/Build Signals
Build both plugin and built-in paths. Runtime checks should confirm BCA firmware vendor detection uses these ops, SAE is absent from feature flags, and firmware events up to the configured range can register handlers.
