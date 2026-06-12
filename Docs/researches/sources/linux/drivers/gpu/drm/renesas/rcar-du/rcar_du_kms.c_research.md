# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_kms.c

## Purpose
`rcar_du_kms.c` implements R-Car DU DRM/KMS setup: pixel format metadata, framebuffer validation/creation, dumb-buffer creation, PRIME import behavior, atomic check/commit tail, encoder/VSP/CMM discovery, group initialization, CRTC creation, writeback setup, and mode-config initialization.

## Important APIs/Data Structures
- `rcar_du_format_infos[]` maps DRM fourcc formats to V4L2 formats, bits-per-pixel, plane count, chroma subsampling, and DU register fields.
- Public APIs include `rcar_du_format_info()`, `rcar_du_gem_prime_import_sg_table()`, `rcar_du_dumb_create()`, and `rcar_du_modeset_init()`.
- Mode config callbacks are `rcar_du_fb_create()`, `rcar_du_atomic_check()`, and `rcar_du_atomic_commit_tail()`.
- Initialization helpers handle encoders, properties, VSPs, CMMs, and cleanup.

## Control Flow
- Modeset init initializes DRM mode config, cleanup action, min/max dimensions, custom color-key property, vblank handling, groups, optional VSPs, optional CMMs, CRTCs, encoders, writeback connectors, DPAD0 default source, mode-config reset, and polling.
- Framebuffer creation validates format support, pitch alignment/limits, and chroma pitch consistency before calling `drm_gem_fb_create()`.
- Atomic check delegates to DRM helpers, then to local plane allocation for non-VSP configurations.
- Commit tail stores DPAD routing from new CRTC states, runs modeset disables, plane commits, modeset enables, signals hardware completion, waits for flips, and cleans up planes.

## Dependencies
- Includes DRM atomic, framebuffer, GEM DMA, managed, probe, and vblank helpers; Linux OF graph/platform/DMA-buf helpers; and local CRTC/driver/encoder/KMS/register/VSP/writeback headers.
- Depends on CMM, VSP, and writeback APIs when those features are configured.

## Integration Points
- Called by `rcar_du_drv.c` during platform probe.
- Creates all core objects consumed by CRTC, plane, group, encoder, VSP, CMM, and writeback code.
- Device-tree graph endpoints define encoder pipelines; `renesas,vsps` and `renesas,cmms` properties connect compositors and CMMs.

## Risks
- Framebuffer pitch constraints differ by generation and quirk; wrong validation can reject valid buffers or permit invalid scanout.
- Atomic commit tail is responsible for global DPAD routing state before CRTC start, so ordering matters.
- Probe deferral can come from encoders, VSPs, CMMs, clocks, or bridges.
- The local source contains a duplicated `of_graph_parse_endpoint()` line in encoder initialization; this is a build/review signal in this training tree.

## Test/Build Signals
- Build with Gen2/Gen3, VSP on/off, CMM on/off, writeback on/off, and multiple encoder options.
- Runtime validation includes framebuffer creation for supported/unsupported formats, dumb-buffer pitch alignment, atomic plane allocation, DT endpoint discovery, CMM phandle handling, and writeback connector creation.
