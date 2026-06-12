# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/module.c

## Purpose
This file is the module entry/exit wrapper for the brcmfmac WCC plugin. It registers and unregisters the WCC firmware-vendor operation table.

## Important APIs/Data Structures
`brcmf_wcc_init()` calls `brcmf_fwvid_register_vendor(BRCMF_FWVENDOR_WCC, THIS_MODULE, &brcmf_wcc_ops)`. `brcmf_wcc_exit()` calls `brcmf_fwvid_unregister_vendor()` with the same vendor and module. Module metadata declares description, dual BSD/GPL license, and `MODULE_IMPORT_NS("BRCMFMAC")`.

## Control Flow
At module load, `module_init()` invokes registration and returns any error to the module loader. At unload, `module_exit()` unregisters the vendor operations.

## Dependencies
It depends on Linux module APIs and brcmfmac internal firmware-vendor registration. `vops.h` provides the operation table declaration.

## Integration Points
The file is linked by the WCC Makefile into `brcmfmac-wcc.ko`. Its registration makes the operations in `core.c` discoverable when brcmfmac chooses `BRCMF_FWVENDOR_WCC`.

## Risks
Registration and unregistration must use matching vendor/module identities. If the brcmfmac namespace import or exported symbols change, module loading will fail. Unload safety depends on the core firmware-vendor registry preventing removal while operations are in active use.

## Test/Build Signals
Build signals include successful module link and namespace import. Runtime validation is module load/unload, WCC vendor registration success, and absence of dangling operation calls after unload.
