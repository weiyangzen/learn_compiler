# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/vops.h

## Purpose
Declares the Cypress vendor-operations object for use by the module registration code.

## Important APIs/data structures
Exposes `extern const struct brcmf_fwvid_ops brcmf_cyw_ops` and defines `CYW_VOPS` as a pointer to that object.

## Control flow
`module.c` includes this header and passes `brcmf_cyw_ops` to the fwvid registration API. `core.c` defines the object.

## Dependencies
Depends on the `struct brcmf_fwvid_ops` declaration from the included compilation context. The header itself uses only a guard and the external declaration.

## Integration points
This is the small link contract between the CYW vendor implementation and module init/exit wrapper.

## Risks
Any rename or type change in `fwvid` must be reflected here. The macro is currently not necessary for `module.c`, but it gives a stable alias if other vendor selection code wants it.

## Test/build signals
Compile/link validation confirms exactly one definition of `brcmf_cyw_ops` and successful reference from the module object.
