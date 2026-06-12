# Research: sources/linux/drivers/media/platform/chips-media/wave5/Kconfig

## Purpose
`Kconfig` defines the build option for the Chips&Media Wave5 stateful codec driver.

## Important APIs/data structures
The single symbol is `VIDEO_WAVE_VPU`, a tristate named "Chips&Media Wave Codec Driver". It depends on V4L2 mem2mem support, `VIDEO_DEV`, device tree (`OF`), and either `ARCH_K3` or `COMPILE_TEST`. It selects `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, and `GENERIC_ALLOCATOR`.

## Control flow
There is no runtime control flow. At configuration time, enabling this symbol determines whether the Wave5 objects are built into the kernel, built as the `wave5` module, or omitted.

## Dependencies
The dependencies express the driver's runtime and compile-time assumptions: V4L2 device APIs, mem2mem framework, device tree probing, DMA-contiguous/vmalloc vb2 memory helpers, and generic allocator support for SRAM pools.

## Integration points
This symbol feeds the Wave5 `Makefile`, where `obj-$(CONFIG_VIDEO_WAVE_VPU)` builds `wave5.o`. It integrates the driver into media platform driver menus and restricts normal enablement to K3 platforms while allowing compile-test coverage elsewhere.

## Risks
The `ARCH_K3 || COMPILE_TEST` gate means non-K3 platforms need Kconfig changes before normal enablement. Selected helper libraries increase the driver's build surface, so dependency drift in V4L2/vb2 APIs can break compile-test builds.

## Test/build signals
Build validation should cover `VIDEO_WAVE_VPU=y`, `m`, and disabled configurations. The help text states the module name is `wave5`, matching the Makefile target.
