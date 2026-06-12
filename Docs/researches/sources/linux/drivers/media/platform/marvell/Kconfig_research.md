# Research: sources/linux/drivers/media/platform/marvell/Kconfig

## Purpose
This Kconfig file exposes Marvell media platform camera controller options for the 88ALP01 Cafe CCIC and Armada 610/MMP integrated camera controller.

## Important APIs/Data Structures
- `config VIDEO_CAFE_CCIC` enables the Marvell 88ALP01 Cafe CMOS Camera Controller.
- `config VIDEO_MMP_CAMERA` enables the Marvell Armada 610 integrated camera controller.
- Both options select `V4L2_ASYNC`, OV7670 sensor autoselection when enabled, and all three supported vb2 memory backends: vmalloc, DMA-contig, and DMA-SG.
- Cafe depends on `PCI`, `I2C`, `VIDEO_DEV`, and `COMMON_CLK`; MMP depends on `I2C`, `VIDEO_DEV`, `ARCH_MMP || COMPILE_TEST`, and `COMMON_CLK`, and selects `I2C_GPIO`.

## Control Flow
There is no runtime control flow. The file determines which Marvell platform glue and shared camera core objects are built and what support libraries are selected.

## Dependencies
- Relies on V4L platform driver support and camera sensor support from the broader media tree.
- Selects multiple vb2 backends because the shared `mcam-core` can operate in vmalloc, contiguous DMA, or scatter-gather modes.

## Integration Points
- Symbols are consumed by the Marvell Makefile to build `cafe_ccic.o`, `mmp_camera.o`, and the shared `mcam-core.o`.
- The OV7670 autoselect aligns with both platform drivers' expected sensor integration.

## Risks
- Selecting all vb2 memory backends increases build surface and can hide which buffer mode a given platform actually exercises.
- Cafe and MMP share `mcam-core.o`; configuration combinations must avoid duplicate or missing symbol issues.

## Test/Build Signals
- Build `CONFIG_VIDEO_CAFE_CCIC=m` for PCI Cafe coverage.
- Build `CONFIG_VIDEO_MMP_CAMERA=m` with `COMPILE_TEST` for platform-driver and shared-core coverage.
- Verify that `V4L2_ASYNC` and vb2 backend selections are present when either driver is enabled.
