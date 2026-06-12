# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/wcc/vops.h

## Purpose
This header exposes the WCC firmware-vendor operation table to the WCC module source files.

## Important APIs/Data Structures
It declares `extern const struct brcmf_fwvid_ops brcmf_wcc_ops` and defines `WCC_VOPS` as `(&brcmf_wcc_ops)`.

## Control Flow
There is no runtime flow in the header. `module.c` includes it to register the operations defined by `core.c`.

## Dependencies
It depends on the brcmfmac `struct brcmf_fwvid_ops` type being visible to including files through their own included headers.

## Integration Points
The header is the small contract between `core.c` and `module.c`, preventing duplicate declarations and keeping the operation table symbol shared across the WCC plugin.

## Risks
The `WCC_VOPS` macro is currently unused in the listed files, so changes should avoid introducing divergent aliases. A signature mismatch would surface as a compile error in WCC module builds.

## Test/Build Signals
Successful compilation of `core.c` and `module.c` confirms the declaration remains consistent with the operation table definition.
