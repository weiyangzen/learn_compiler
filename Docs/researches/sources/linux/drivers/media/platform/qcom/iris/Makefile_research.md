# Research: sources/linux/drivers/media/platform/qcom/iris/Makefile

## Purpose

This Makefile defines the object composition for the Qualcomm Iris media driver module or built-in object.

## Important APIs/Data Structures

- `qcom-iris-objs` lists the component object files linked into `qcom-iris.o`.
- The list covers buffer management, common/core logic, controls, firmware, HFI command/response layers for gen1/gen2, queues, platform descriptions, power, probe, resources, state, utilities, V4L2 entry points, vb2 integration, decode/encode paths, and VPU generation support.
- `ifeq ($(CONFIG_VIDEO_QCOM_VENUS),)` conditionally adds `iris_platform_gen1.o` only when the Venus driver is not configured.
- `obj-$(CONFIG_VIDEO_QCOM_IRIS) += qcom-iris.o` connects the aggregate object to the Kconfig symbol.

## Control Flow

Kbuild expands `qcom-iris-objs` when `CONFIG_VIDEO_QCOM_IRIS` is enabled. Most objects are always linked into the aggregate driver; the gen1 platform object is omitted when `CONFIG_VIDEO_QCOM_VENUS` is set, preventing overlapping gen1 platform support with Venus.

## Dependencies

The Makefile depends on the Kconfig symbols `CONFIG_VIDEO_QCOM_IRIS` and `CONFIG_VIDEO_QCOM_VENUS`. Individual object files depend on source files in the same Iris directory, but this report is limited to the Makefile and does not inspect those sources.

## Integration Points

This file is the build-system bridge from the media platform directory to the Iris driver implementation. It works with `Kconfig` to decide whether Iris is built and whether gen1 platform support is included.

## Risks

The conditional exclusion tied to Venus means build behavior changes depending on another Qualcomm video driver. Missing any object from `qcom-iris-objs` can produce link failures or missing runtime feature support. The object list includes both decode and encode related files, which should stay aligned with Kconfig help and driver registration behavior.

## Test/Build Signals

Build validation should cover `CONFIG_VIDEO_QCOM_IRIS=y`, `CONFIG_VIDEO_QCOM_IRIS=m`, with and without `CONFIG_VIDEO_QCOM_VENUS`, and ensure `qcom-iris.o` links cleanly in each case. A quick signal is whether `iris_platform_gen1.o` appears only in non-Venus builds.
