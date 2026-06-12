# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/module.c

## Purpose
Provides module init/exit glue for the Cypress/Infineon brcmfmac vendor plugin.

## Important APIs/data structures
`brcmf_cyw_init` calls `brcmf_fwvid_register_vendor` with `BRCMF_FWVENDOR_CYW`, `THIS_MODULE`, and `brcmf_cyw_ops`. `brcmf_cyw_exit` unregisters the same vendor. Module metadata declares description, dual BSD/GPL license, and imports the `BRCMFMAC` namespace.

## Control flow
On module load, the vendor operations become discoverable to the main brcmfmac driver through the firmware-vendor dispatch layer. On unload, the vendor registration is removed.

## Dependencies
Includes Linux module support, `bus.h`, `core.h`, `fwvid.h`, and local `vops.h`. It depends on exported vendor registration functions from the main driver.

## Integration points
Built by `cyw/Makefile` as part of `brcmfmac-cyw`. It supplies the registration wrapper around the implementation in `cyw/core.c`.

## Risks
Module namespace import must match the exported symbols. Unregistering while devices still use vendor ops would be unsafe unless the fwvid layer handles module references correctly.

## Test/build signals
Build should create a loadable module. Load/unload tests should show clean vendor registration and no unresolved symbols.
