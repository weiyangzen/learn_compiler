# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/Makefile

## Purpose
This Makefile builds the BCA firmware-vendor plugin module for brcmfmac.

## Important APIs/Data Structures
It adds include paths for the BCA directory, parent brcmfmac directory, and shared brcm80211 include directory. It builds `brcmfmac-bca.o` from `core.o` and `module.o`.

## Control Flow
When this directory is entered as a module build, Kbuild emits a separate `brcmfmac-bca` module containing BCA vendor operations and module registration code.

## Dependencies
The module depends on brcmfmac core headers, shared Broadcom include headers, and exported `BRCMFMAC` namespace symbols used by the registration code.

## Integration Points
The parent brcmfmac Makefile enters this directory when `CONFIG_BRCMFMAC=m`. The built plugin registers BCA firmware vendor operations with the main brcmfmac driver at module load.

## Risks
The plugin must be built and loaded with a compatible brcmfmac module. Include path mistakes can cause it to pick incompatible local headers. Built-in brcmfmac uses `bca/core.o` directly instead of this module wrapper.

## Test/Build Signals
Build `CONFIG_BRCMFMAC=m` and verify `brcmfmac-bca.ko` is produced and can resolve/import the `BRCMFMAC` namespace.
