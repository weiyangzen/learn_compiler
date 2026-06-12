# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bca/vops.h

## Purpose
This header exposes BCA firmware-vendor operations to the BCA plugin module and built-in brcmfmac vendor dispatch code.

## Important APIs/Data Structures
It declares `extern const struct brcmf_fwvid_ops brcmf_bca_ops` and defines `BCA_VOPS` as `(&brcmf_bca_ops)`.

## Control Flow
The header has no runtime flow. `module.c` uses the declaration during plugin registration, while built-in vendor selection can use the macro to reference BCA ops.

## Dependencies
It depends on `struct brcmf_fwvid_ops` being declared by including brcmfmac firmware-vendor headers before or alongside this header.

## Integration Points
This is the link between `core.c`, which defines the ops, and `module.c`, which registers them for `BRCMF_FWVENDOR_BCA`.

## Risks
The header intentionally does not include the fwvid type definition itself, so include order matters. Any rename of `brcmf_bca_ops` must update both the definition and registration code.

## Test/Build Signals
Compile the BCA plugin and built-in brcmfmac path. Link success confirms the ops declaration matches the definition in `core.c`.
