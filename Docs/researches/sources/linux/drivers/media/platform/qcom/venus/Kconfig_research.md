# Research: sources/linux/drivers/media/platform/qcom/venus/Kconfig

## Purpose
This Kconfig entry exposes the Qualcomm Venus V4L2 encoder/decoder driver as `VIDEO_QCOM_VENUS`. It defines when the driver can be built and which kernel subsystems are selected.

## Important APIs/Data Structures
The key symbol is `config VIDEO_QCOM_VENUS`, a tristate option. It selects `QCOM_MDT_LOADER`, `QCOM_SCM`, `VIDEOBUF2_DMA_CONTIG`, and `V4L2_MEM2MEM_DEV`, and selects `OF_DYNAMIC` for Qualcomm architecture builds.

## Control Flow
There is no runtime control flow. At configuration time, dependency resolution determines whether Venus objects from the Makefile are compiled built-in, as modules, or omitted.

## Dependencies
The option depends on memory-to-memory V4L2 drivers, video device support, Qualcomm SMEM, and either a Qualcomm ARM64 IOMMU build or `COMPILE_TEST`.

## Integration Points
The symbol controls compilation of `venus-core`, `venus-dec`, and `venus-enc` objects. Its selected subsystems match firmware loading, SCM secure monitor calls, DMA-contiguous vb2 queues, and V4L2 mem2mem integration used by the source files in this subset.

## Risks
Dependency drift can create compile-test configurations that build but cannot run on hardware. Selecting SCM and MDT loader is required by firmware paths; removing either would break boot. `OF_DYNAMIC` affects dynamic decoder/encoder child-node creation.

## Test/Build Signals
Expected build signals are successful `VIDEO_QCOM_VENUS=m` or built-in compilation under eligible configs. Runtime signals are driver probe availability, firmware loading, V4L2 device registration, and media mem2mem node creation.
