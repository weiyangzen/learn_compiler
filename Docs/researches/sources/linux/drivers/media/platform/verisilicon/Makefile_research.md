# Research: sources/linux/drivers/media/platform/verisilicon/Makefile

## Purpose

This Makefile defines how the Verisilicon/Hantro VPU media driver is built. It creates the `hantro-vpu.o` composite object from common driver, V4L2, post-processing, codec, and per-SoC hardware implementation objects selected by Kconfig symbols.

## Important APIs/Data Structures

- `obj-$(CONFIG_VIDEO_HANTRO) += hantro-vpu.o` makes the composite object depend on the main Hantro Kconfig option.
- `hantro-vpu-y` lists always-included common objects: core driver, V4L2 interface, postprocessor, JPEG encoder, G1/G2 cores, H.264/MPEG2/VP8/HEVC/VP9 codec support, and codec helper files.
- `hantro-vpu-$(CONFIG_VIDEO_HANTRO_IMX8M)` adds `imx8m_vpu_hw.o`.
- `hantro-vpu-$(CONFIG_VIDEO_HANTRO_SAMA5D4)` adds `sama5d4_vdec_hw.o`.
- `hantro-vpu-$(CONFIG_VIDEO_HANTRO_ROCKCHIP)` adds Rockchip JPEG/H.264/MPEG2/VP8/AV1 hardware and AV1 helper objects.
- `hantro-vpu-$(CONFIG_VIDEO_HANTRO_SUNXI)` adds `sunxi_vpu_hw.o`.
- `hantro-vpu-$(CONFIG_VIDEO_HANTRO_STM32MP25)` adds `stm32mp25_vpu_hw.o`.

## Control Flow

- Kbuild first includes `hantro-vpu.o` only when `CONFIG_VIDEO_HANTRO` is enabled.
- The base object list is always linked into the composite object for the main driver.
- Conditional append lines add platform-specific hardware descriptions and codec implementations according to the SoC Kconfig bools.
- When `CONFIG_VIDEO_HANTRO=m`, the linked result is the `hantro-vpu` kernel module named in Kconfig help text.

## Dependencies

- Direct dependencies are the Kconfig symbols defined in the adjacent `Kconfig`.
- The object list assumes source files such as `hantro_drv.c`, `hantro_v4l2.c`, codec helpers, and SoC hardware files exist in the same directory.
- Common objects depend on V4L2 mem2mem, vb2, media controller, and codec helper Kconfig selections made by `VIDEO_HANTRO`.

## Integration Points

- This file is the build bridge from Kconfig choices to compiled Verisilicon driver code.
- SoC-specific hardware tables become part of the same `hantro-vpu` module rather than separate modules.
- Codec support is linked into the common driver and then constrained at runtime by hardware variant capabilities in the platform-specific code.

## Risks

- Adding a source file without updating this Makefile leaves it unbuilt even if Kconfig exposes the feature.
- Removing or renaming an object without adjusting this list causes build failures when the relevant symbol is enabled.
- Rockchip support pulls several codec-specific objects, including AV1 helpers, so partial Rockchip build changes can break the composite link.
- Because all selected support links into one module, symbol collisions or missing common helpers can affect every enabled platform variant.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_HANTRO=y` or `m` should build the common object set successfully.
- Platform signal: toggling each `VIDEO_HANTRO_*` bool should add or remove the corresponding SoC object files from the build.
- Link signal: the final composite object should resolve codec and hardware-operation references across common and platform-specific objects.
- Module signal: modular builds should produce `hantro-vpu.ko`.
