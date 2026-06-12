# Research: sources/linux/drivers/media/platform/mediatek/jpeg/Kconfig

## Purpose
This Kconfig file defines the MediaTek JPEG codec mem2mem driver option.

## Important APIs/Data Structures
- Defines `config VIDEO_MEDIATEK_JPEG` as a tristate `Mediatek JPEG Codec driver`.
- Depends on `V4L_MEM2MEM_DRIVERS`, MediaTek IOMMU support or `COMPILE_TEST`, `VIDEO_DEV`, `ARCH_MEDIATEK || COMPILE_TEST`, and `MTK_SMI || (COMPILE_TEST && MTK_SMI=n)`.
- Selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.
- Documents the module name as `mtk-jpeg`.

## Control Flow
There is no runtime control flow. It determines whether the JPEG codec objects are built and ensures required media helpers are selected.

## Dependencies
- Requires V4L2 mem2mem and video-device infrastructure.
- Requires MediaTek memory/IOMMU/SMI integration for normal hardware builds, with compile-test escape hatches.

## Integration Points
- The symbol is consumed by the JPEG Makefile to build the core, parser, encoder hardware, and decoder hardware objects.
- Selected vb2 DMA-contig support matches the core queue setup.

## Risks
- The dependency expression allows compile-test builds without full MediaTek SMI runtime support, so runtime behavior still requires real platform dependencies.
- Hardware generation differences are handled in source variants rather than separate Kconfig symbols.

## Test/Build Signals
- Build with `CONFIG_VIDEO_MEDIATEK_JPEG=m` on MediaTek and compile-test configurations.
- Kconfig should select `V4L2_MEM2MEM_DEV` and `VIDEOBUF2_DMA_CONTIG` automatically.
