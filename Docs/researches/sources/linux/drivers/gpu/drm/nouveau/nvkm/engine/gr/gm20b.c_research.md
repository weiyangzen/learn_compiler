# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/gm20b.c

## Purpose
This file implements the Tegra GM20B Maxwell-B graphics variant. It combines GK20A-style firmware-driven initialization with GM200/GM107 graphics helpers and GM20B-specific secure-boot descriptor handling.

## Important APIs/Data Structures
Exported APIs are `gm20b_gr_acr_bld_write()`, `gm20b_gr_acr_bld_patch()`, and `gm20b_gr_fecs_acr`. Static hooks include `gm20b_gr_init_gpc_mmu()`, `gm20b_gr_set_hww_esr_report_mask()`, `gm20b_gr_load()`, and `gm20b_gr`.

## Control Flow
`gm20b_gr_new()` delegates to `gf100_gr_new_()`. The loader fetches signed FECS boot/inst/data/signature through ACR, loads GPCCS inst/data as regular blobs, marks firmware mode, and loads software init packs. Runtime init reuses `gk20a_gr_init()`, which uses GM20B MMU and HWW report mask hooks.

## Dependencies
Dependencies include GF100 common code, GK20A init and firmware conversion helpers, GM200 no-firmware behavior and topology helpers, GM20B ACR descriptor format, FLCN headers, and Tegra-210 firmware declarations.

## Integration Points
`gp10b.c` reuses GM20B ACR descriptor write/patch functions and `gm20b_gr_fecs_acr`. The file bridges Tegra secure boot behavior with the shared GF100 graphics engine.

## Risks
The MMU path attempts to bypass secure boot if `device->acr` is absent and warns that failure is likely. FECS is secure-loaded while GPCCS is loaded directly, so boot behavior depends on platform security configuration. Firmware absence is fatal through `gm200_gr_nofw()`.

## Test/Build Signals
Build validates exported ACR functions used by GP10B. Runtime signals include successful FECS ACR load, GPCCS blob load, no secure-boot bypass warning on properly configured systems, and no FECS/GPCCS scrubbing timeout.
