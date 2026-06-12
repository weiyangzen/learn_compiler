# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/gk20a.c

## Purpose
This file supports Tegra GK20A GR and provides helpers for converting NVIDIA firmware register-list blobs into `gf100_gr_pack` structures. Those conversion helpers are later reused by GM20B, GM200, Pascal, and Ampere loaders.

## Important APIs/Data Structures
The firmware blob formats are `struct gk20a_fw_av` and `struct gk20a_fw_aiv`. Exported conversion APIs include `gk20a_gr_av_to_init_()`, `gk20a_gr_av_to_init()`, `gk20a_gr_aiv_to_init()`, and `gk20a_gr_av_to_method()`. The file also defines `gk20a_gr_init()`, a report-mask hook, `gk20a_gr`, `gk20a_gr_load()`, and `gk20a_gr_fwif`.

## Control Flow
The loader pulls FECS/GPCCS instruction/data blobs, marks firmware mode, and calls `gk20a_gr_load_sw()` for software register lists. `gk20a_gr_init()` performs a Tegra-specific subset of GR initialization, using firmware-provided non-context, context, bundle, and method packs instead of hardcoded MMIO arrays.

## Dependencies
The file depends on `gf100.h`, `ctxgf100.h`, core firmware loading, timer, NVIF classes, and common GF100/GK104 helpers. Firmware blob conversion depends on packed address/value ordering and pitch/count assumptions.

## Integration Points
The conversion helpers are declared in `gf100.h` and reused by `gm200.c`, `gm20b.c`, and `ga102.c`. `gk20a_gr_new()` plugs GK20A into `gf100_gr_new_()` with a firmware-only interface.

## Risks
Blob parsing is size/layout sensitive; malformed firmware can produce bad register packs. GK20A lacks the normal no-firmware fallback. The custom init path must still produce state compatible with shared context creation.

## Test/Build Signals
Build validates exported converter symbols. Runtime signals include successful firmware blob loading, correct conversion of SW bundles/methods, FECS readiness, and working Kepler-C classes on Tegra GK20A.
