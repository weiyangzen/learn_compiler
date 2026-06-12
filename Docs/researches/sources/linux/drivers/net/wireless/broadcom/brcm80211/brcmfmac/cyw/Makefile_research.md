# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/Makefile

## Purpose
Builds the Cypress/Infineon brcmfmac vendor plugin module.

## Important APIs/data structures
Defines include search paths with `ccflags-y` for the vendor directory, parent brcmfmac directory, and shared include directory. Declares `obj-m += brcmfmac-cyw.o` and composes that module from `core.o` and `module.o`.

## Control flow
Kbuild compiles this directory as a module named `brcmfmac-cyw`. The module init code in `module.c` registers Cypress vendor operations with the core brcmfmac vendor-dispatch layer.

## Dependencies
Depends on kbuild, the brcmfmac parent headers, and shared Broadcom include headers. The objects depend on `fwvid`, `core`, `bus`, `fwil`, and `fweh` symbols exported by the main brcmfmac build.

## Integration points
This plugin supplies vendor-specific cfg80211 operation overrides, event mapping, event activation, and SAE/external-auth handling for CYW firmware variants.

## Risks
Include paths intentionally reach parent and shared include directories; moving the file or changing directory layout can break builds. The plugin is `obj-m`, so symbol namespaces and module import declarations must match the main driver.

## Test/build signals
A module build should produce `brcmfmac-cyw.ko`. Load-time validation is successful registration through `brcmf_fwvid_register_vendor`.
