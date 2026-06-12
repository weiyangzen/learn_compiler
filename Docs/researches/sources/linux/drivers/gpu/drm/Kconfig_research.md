# Research: sources/linux/drivers/gpu/drm/Kconfig

## Purpose

This Kconfig file defines the Direct Rendering Manager subsystem entry point, core DRM helper symbols, memory-management helper symbols, panic/RAS/debug-related options, and the source list for individual DRM drivers. It is the main configuration graph for enabling DRM core support and selecting driver-specific Kconfig fragments.

## Important APIs/Data Structures

The top symbol is `CONFIG_DRM`, a tristate menuconfig that depends on DMA-capable systems and selects core facilities such as panel orientation quirks, HDMI, I2C, dma-buf, sync files, `KCMP`, and `VIDEO`.

Important helper symbols include `DRM_MIPI_DBI`, `DRM_MIPI_DSI`, `DRM_KMS_HELPER`, `DRM_DRAW`, `DRM_CLIENT`, `DRM_TTM`, `DRM_EXEC`, `DRM_GPUVM`, `DRM_GPUSVM`, `DRM_BUDDY`, `DRM_VRAM_HELPER`, `DRM_TTM_HELPER`, `DRM_GEM_DMA_HELPER`, `DRM_GEM_SHMEM_HELPER`, `DRM_SUBALLOC_HELPER`, `DRM_SCHED`, `DRM_PANEL_BACKLIGHT_QUIRKS`, and `DRM_PRIVACY_SCREEN`.

User-visible feature options include DRM panic display settings, RAS support, EDID firmware loading, and debug options sourced from `Kconfig.debug`.

## Control Flow

Kconfig first presents the DRM subsystem menu, then enters a debug submenu, then defines helper symbols inside `if DRM`. Helper symbols select their lower-level dependencies, and later `source` statements include driver Kconfig files in sorted order. After `endif`, a few shared or debug symbols remain available with their own DRM dependencies.

## Dependencies

The file depends on global kernel configuration features including AGP, DMA, I2C, HDMI, dma-buf, sync files, MMU, HMM, MMU notifiers, stack traces, fonts, Rust, zlib, debugfs, netlink, and KUnit. Driver sources pulled in by this file add many more per-driver dependencies.

## Integration Points

This file integrates the DRM core with driver families such as ADP, AMDGPU, i915, nouveau, radeon, vc4, xe, and many embedded display controllers. `DRM_BUDDY` selects `GPU_BUDDY`, linking the DRM memory allocator wrapper to the generic GPU buddy implementation. `DRM_ADP` and `DRM_AMDGPU` are sourced directly from files included in this work item.

## Risks

Misconfigured `select` chains can pull in helpers without their runtime prerequisites, while missing selects cause link failures in drivers that assume helper APIs are present. The broad driver source list is order-sensitive for menu organization and can create dependency cycles if new fragments are careless. Panic QR code options introduce Rust/zlib dependencies that must remain guarded.

## Test/Build Signals

Build signals include `CONFIG_DRM` compiling the core object, helper symbols compiling their matching objects in `drm/Makefile`, and driver Kconfig fragments appearing in menuconfig. `CONFIG_DRM_BUDDY` should select `CONFIG_GPU_BUDDY`. KUnit options in `Kconfig.debug` and this file should compile DRM unit tests when enabled.
