# Research: sources/linux/drivers/media/platform/mediatek/vpu/Makefile

## Purpose

This Makefile builds the MediaTek VPU driver object when `CONFIG_VIDEO_MEDIATEK_VPU` is enabled.

## Important APIs/Data Structures

- `mtk-vpu-y += mtk_vpu.o` defines the composite object contents.
- `obj-$(CONFIG_VIDEO_MEDIATEK_VPU) += mtk-vpu.o` links the object into the kernel or module according to the Kconfig tristate.

## Control Flow

- Kbuild compiles `mtk_vpu.c` into `mtk_vpu.o`, then links it into `mtk-vpu.o`.
- Module or built-in output is controlled entirely by `CONFIG_VIDEO_MEDIATEK_VPU`.

## Dependencies

- Depends on the Kconfig symbol defined in `Kconfig`.
- The compiled source depends on platform, firmware, clock, DMA, debugfs, IRQ, and media-related kernel facilities.

## Integration Points

- Produces the driver that exports VPU helper symbols consumed by MediaTek codec drivers.
- The module name aligns with Kconfig help text: `mtk-vpu`.

## Risks

- Adding new VPU helper source files requires updating `mtk-vpu-y`.
- If the Kconfig symbol is not enabled, codec code requiring legacy VPU support may fail to probe at runtime even if it compiles through another firmware path.

## Test/Build Signals

- Build output should include `mtk-vpu.o` when `VIDEO_MEDIATEK_VPU` is enabled.
- Link errors for symbols implemented in `mtk_vpu.c` indicate Makefile or config selection problems.
