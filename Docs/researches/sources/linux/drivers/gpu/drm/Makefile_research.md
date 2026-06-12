# Research: sources/linux/drivers/gpu/drm/Makefile

## Purpose

This Makefile builds the DRM core, helpers, memory managers, display helpers, tests, and per-driver subdirectories. It also applies DRM-local warning policy, optional dynamic-debug flags, optional warnings-as-errors, and optional header self-test targets.

## Important APIs/Data Structures

The main aggregate object is `drm.o`, assembled from core files such as atomic state, authentication, bridge, cache, connectors, CRTCs, GEM, ioctl, lease, modes, planes, prime, properties, sync objects, sysfs, trace points, vblank, VMA manager, and writeback.

Helper aggregate objects include `drm_dma_helper.o`, `drm_shmem_helper.o`, `drm_suballoc_helper.o`, `drm_vram_helper.o`, `drm_ttm_helper.o`, and `drm_kms_helper.o`. Direct object rules include `drm_exec.o`, `drm_gpuvm.o`, `drm_buddy.o`, `drm_mipi_dbi.o`, and `drm_mipi_dsi.o`.

## Control Flow

Kbuild collects objects according to `CONFIG_DRM` and helper symbols, then descends into driver subdirectories according to their config symbols. The file first sets warnings, then defines core objects, then conditional additions, then helper objects, then the driver directory list. Header tests are generated from matching `drm_*.h` and display headers when `CONFIG_DRM_HEADER_TEST` is enabled.

## Dependencies

This file consumes a large set of configuration symbols from `drivers/gpu/drm/Kconfig` and driver Kconfig fragments. It depends on the kernel Kbuild infrastructure, compiler option probing through `cc-option`, `KBUILD_EXTRA_WARN`, `KERNELDOC`, and `PYTHON3`.

## Integration Points

It links `CONFIG_DRM_BUDDY` to `drm_buddy.o`, `CONFIG_DRM_GEM_DMA_HELPER` to DMA GEM helper objects used by the ADP driver, `CONFIG_DRM_MIPI_DSI` to MIPI DSI support used by ADP MIPI, and `CONFIG_DRM_AMDGPU` to the AMDGPU and AMDXCP subdirectories. It also includes `obj-$(CONFIG_DRM_ADP) += adp/`.

## Risks

The file deliberately enables many W=1 warnings locally, so new DRM code is more likely to fail noisy builds than other subsystems. Aggregate object composition must match Kconfig dependencies or link failures result. Driver directory ordering can matter for built-in init and symbol availability. Header-test generation depends on shell `find` output and kernel-doc behavior.

## Test/Build Signals

Build signals include `drm.o` for `CONFIG_DRM`, helper aggregate objects for selected helpers, `adp/` when `CONFIG_DRM_ADP` is enabled, and `amd/amdgpu/` plus `amd/amdxcp/` when `CONFIG_DRM_AMDGPU` is enabled. With `CONFIG_DRM_HEADER_TEST`, `.hdrtest` targets should compile and pass kernel-doc checks.
