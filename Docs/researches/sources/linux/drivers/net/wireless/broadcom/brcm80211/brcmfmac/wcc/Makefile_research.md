# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/Makefile

## Purpose
This Makefile fragment builds the brcmfmac WCC firmware-vendor plugin module. It supplies include paths and composes the module from the WCC core and module entry source files.

## Important APIs/Data Structures
The key build variables are `ccflags-y`, `obj-m`, and `brcmfmac-wcc-objs`. `ccflags-y` points at the WCC directory, parent brcmfmac directory, and shared include directory. `obj-m += brcmfmac-wcc.o` declares an external/loadable module. `brcmfmac-wcc-objs` lists `core.o` and `module.o`.

## Control Flow
There is no C control flow. Kbuild uses the fragment to compile the two object files and link them into `brcmfmac-wcc.ko`.

## Dependencies
The build depends on brcmfmac headers in the parent directory and Broadcom shared include headers. It also assumes the surrounding kernel build exports the symbols imported by the module, including the `BRCMFMAC` namespace.

## Integration Points
The module produced here registers `BRCMF_FWVENDOR_WCC` operations at load time through `module.c`. The include path setup lets `core.c` use brcmfmac internal headers such as `core.h`, `bus.h`, `fwvid.h`, and `cfg80211.h`.

## Risks
Incorrect include paths will break standalone module builds. Adding objects without updating `brcmfmac-wcc-objs` leaves code unlinked. Because this is `obj-m`, integration differs from built-in brcmfmac objects and relies on module symbol visibility.

## Test/Build Signals
The main signal is successful kernel module compilation of `brcmfmac-wcc.ko`. Load-time validation should confirm module import namespace resolution and vendor registration logs.
