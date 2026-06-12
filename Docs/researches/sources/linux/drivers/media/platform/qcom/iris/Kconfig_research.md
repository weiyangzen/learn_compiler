# Research: sources/linux/drivers/media/platform/qcom/iris/Kconfig

## Purpose

This Kconfig file declares the build-time configuration option for the Qualcomm Iris V4L2 decoder driver.

## Important APIs/Data Structures

- `config VIDEO_QCOM_IRIS` defines a tristate option named "Qualcomm iris V4L2 decoder driver".
- Dependencies require `VIDEO_DEV` and either `ARCH_QCOM` or `COMPILE_TEST`.
- Selected symbols include `V4L2_MEM2MEM_DEV`, `QCOM_MDT_LOADER`, `QCOM_SCM`, and `VIDEOBUF2_DMA_CONTIG`.

## Control Flow

When the option is enabled as built-in or module, Kbuild evaluates the Iris Makefile and builds the `qcom-iris` object set. The help text identifies Iris as a V4L2 accelerator for decode operations on Qualcomm SoCs and notes module selection through `m`.

## Dependencies

The config depends on the generic V4L2 device framework and Qualcomm architecture or compile-test coverage. It selects memory-to-memory V4L2 support, Qualcomm firmware/authentication support through MDT loader and SCM, and contiguous DMA vb2 memory support.

## Integration Points

The symbol `CONFIG_VIDEO_QCOM_IRIS` is consumed by `sources/linux/drivers/media/platform/qcom/iris/Makefile` to build `qcom-iris.o`. The file integrates the Iris driver into the broader media platform Kconfig hierarchy outside this file.

## Risks

Selected dependencies can broaden the build by forcing firmware loader, SCM, mem2mem, and DMA-contig support. The prompt text says decoder driver, while the Makefile also includes encoder-related objects, so maintainers should verify that Kconfig wording matches actual feature scope.

## Test/Build Signals

Build signals include `CONFIG_VIDEO_QCOM_IRIS=m` or `y` causing the Iris object list to compile. Configuration testing should cover Qualcomm defconfig and `COMPILE_TEST` builds and ensure selected dependencies are satisfiable.
