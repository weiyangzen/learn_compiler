# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/crc.h

## Purpose
This header defines NV50 display CRC source enums, notifier context structures, per-head CRC state, generation-specific CRC callbacks, and no-op stubs for builds without debugfs.

## Important APIs/Data Structures
- `enum nv50_crc_source` describes user-visible sources such as none, auto, rg, and output raster variants.
- `enum nv50_crc_source_type` maps a requested source to hardware blocks such as SOR, PIOR, DAC, RG, or SF.
- `struct nv50_crc_notifier_ctx` stores notifier memory and optional CTXDMA object.
- `struct nv50_crc_func` is the backend interface for source selection, context selection, entry extraction, completion detection, and buffer sizing.
- `struct nv50_crc` stores per-head runtime capture state.

## Control Flow
When debugfs is enabled, external display code can call the declared CRC helpers during head registration, vblank handling, atomic check/commit, and DRM CRC source operations. When debugfs is disabled, the same names become stubs or NULL hooks so normal display code can compile without CRC support.

## Dependencies
It depends on Linux mutex types, DRM CRTC/vblank work APIs, NVIF memory, VBIOS types, and nouveau encoder declarations. It is included by `atom.h` and `core.h`, tying CRC state into atomic head state and core function tables.

## Integration Points
Versioned CRC files implement the `crc907d`, `crcc37d`, `crcc57d`, and `crcca7d` function tables declared here. Core generation files attach those tables under `CONFIG_DEBUG_FS`.

## Risks
The conditional compilation boundary must match Kbuild, otherwise callers may reference unavailable CRC symbols. Backend `notifier_len`, `num_entries`, and `flip_threshold` must match the hardware notifier layout to avoid out-of-bounds reads or missed CRCs.

## Test/Build Signals
Build both debugfs and non-debugfs configurations. Runtime signals with debugfs include source validation, successful notifier allocation, vblank CRC reporting, and no context completion timeouts.
