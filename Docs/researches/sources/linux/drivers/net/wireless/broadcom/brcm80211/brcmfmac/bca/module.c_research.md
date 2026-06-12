# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/module.c

## Purpose
This file provides module entry and exit points for the brcmfmac BCA firmware-vendor plugin.

## Important APIs/Data Structures
`brcmf_bca_init` registers `BRCMF_FWVENDOR_BCA` with `brcmf_fwvid_register_vendor`, passing `THIS_MODULE` and `brcmf_bca_ops`. `brcmf_bca_exit` unregisters the same vendor through `brcmf_fwvid_unregister_vendor`. Module metadata declares the description, dual BSD/GPL license, and imported namespace `BRCMFMAC`.

## Control Flow
On module load, the init function registers the BCA vendor operations with the main brcmfmac firmware-vendor registry. On unload, the exit function unregisters them. `module_init` and `module_exit` wire these functions into kernel module lifecycle.

## Dependencies
The file depends on Linux module support, brcmfmac bus/core/fwvid headers, and the `brcmf_bca_ops` declaration from `vops.h`. It requires the main brcmfmac module to export the `BRCMFMAC` namespace.

## Integration Points
This code is used when the BCA vendor support is built as `brcmfmac-bca.ko`. It allows BCA support to be independently loaded while still plugging into the brcmfmac firmware vendor dispatch table.

## Risks
Registration failures propagate from module init and prevent the plugin from loading. Unload must unregister with the same vendor/module pair to avoid stale ops. Loading order and namespace imports must match the main brcmfmac module.

## Test/Build Signals
Build `brcmfmac-bca.ko`, load it with brcmfmac present, confirm vendor registration succeeds, then unload and confirm unregister path is clean.
