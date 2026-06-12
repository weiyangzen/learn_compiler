# Research: sources/linux/drivers/gpu/drm/hisilicon/kirin/Kconfig

## Purpose
- Defines the build-time configuration option for the HiSilicon Kirin DRM driver.
- Captures the platform, DRM, DMA GEM, KMS helper, and MIPI DSI dependencies needed by the Kirin display stack.

## Important APIs/Data Structures
- `config DRM_HISI_KIRIN` is a tristate option for HiSilicon Kirin SoC DRM support.
- Dependencies require `DRM`, device tree (`OF`), and either `ARM64` or `COMPILE_TEST`.
- Selects include `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_GEM_DMA_HELPER`, and `DRM_MIPI_DSI`.

## Control Flow
- There is no runtime flow. During kernel configuration, enabling this symbol makes the Kirin DRM objects eligible for kbuild via the companion Makefile.

## Dependencies
- Depends on the platform being device-tree based and either native ARM64 or compile-test coverage.
- Selected helpers match the implementation's use of componentized KMS, DMA GEM buffers, and MIPI DSI host/bridge APIs.

## Integration Points
- Drives `obj-$(CONFIG_DRM_HISI_KIRIN)` in `Makefile`.
- Provides the user-visible module description that the module will be called `kirin-drm` when built as `m`.

## Risks
- Missing selections would surface as compile/link failures in the Kirin ADE or DSI files.
- Over-broad `COMPILE_TEST` coverage can catch API drift but cannot validate device-tree or hardware sequencing.

## Test/Build Signals
- Primary signal is successful build under `CONFIG_DRM_HISI_KIRIN=y/m`.
- Menu visibility and selected helper symbols should match the driver assumptions in `kirin_drm_drv.c`, `kirin_drm_ade.c`, and `dw_drm_dsi.c`.
