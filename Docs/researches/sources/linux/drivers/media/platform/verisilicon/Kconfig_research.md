# Research: sources/linux/drivers/media/platform/verisilicon/Kconfig

## Purpose

This Kconfig file defines the configuration interface for the Verisilicon/Hantro media platform driver family. It exposes the main Hantro VPU driver option, a HEVC reference-frame-compression option, and per-SoC enable switches for i.MX8M, SAMA5D4, Rockchip, Allwinner H6, and STM32MP25 support.

## Important APIs/Data Structures

- `config VIDEO_HANTRO` is the main tristate that builds the `hantro-vpu` module or built-in driver.
- `config VIDEO_HANTRO_HEVC_RFC` enables HEVC reference-frame compression when the main Hantro driver is enabled.
- `config VIDEO_HANTRO_IMX8M`, `VIDEO_HANTRO_SAMA5D4`, `VIDEO_HANTRO_ROCKCHIP`, `VIDEO_HANTRO_SUNXI`, and `VIDEO_HANTRO_STM32MP25` are bool feature gates for SoC-specific hardware support.
- The main config selects dependencies used by the driver: media controller support, DMA-contig/vmalloc vb2 allocators, V4L2 mem2mem support, and codec helper controls for H.264, JPEG, and VP9.

## Control Flow

- The menu starts with a comment, then `VIDEO_HANTRO` controls whether any Hantro objects are built.
- The SoC-specific bools depend on `VIDEO_HANTRO` and their architecture family or `COMPILE_TEST`; they default to `y` so enabling the main driver on a supported architecture pulls in the platform tables by default.
- `VIDEO_HANTRO_HEVC_RFC` is independent of SoC selection but depends on the main Hantro driver.

## Dependencies

- `VIDEO_HANTRO` depends on one of `ARCH_MXC`, `ARCH_ROCKCHIP`, `ARCH_AT91`, `ARCH_SUNXI`, `ARCH_STM32`, or `COMPILE_TEST`.
- It also depends on `V4L_MEM2MEM_DRIVERS` and `VIDEO_DEV`.
- It selects `MEDIA_CONTROLLER`, `VIDEOBUF2_DMA_CONTIG`, `VIDEOBUF2_VMALLOC`, `V4L2_MEM2MEM_DEV`, `V4L2_H264`, `V4L2_JPEG_HELPER`, and `V4L2_VP9`.
- Per-SoC options depend on their matching architecture or `COMPILE_TEST`.

## Integration Points

- `Makefile` in the same directory consumes these config symbols to decide which objects are included in `hantro-vpu.o`.
- Kernel configuration tools present these prompts to users and distributions.
- The selected V4L2 and vb2 symbols ensure common media framework functionality is available before compiling the driver.

## Risks

- Default-y SoC options can compile more hardware support than a minimal build expects when `VIDEO_HANTRO` is enabled.
- Missing a new SoC symbol here would prevent its Makefile object from being selectable.
- Adding codec functionality may require additional selected V4L2 codec helper symbols; otherwise build or runtime control support can be incomplete.
- `COMPILE_TEST` allows building on non-target architectures, which is useful for coverage but may expose assumptions in platform-specific code.

## Test/Build Signals

- Build signal: enabling `VIDEO_HANTRO=m` should produce module `hantro-vpu`.
- Matrix signal: enabling each SoC bool should pull the matching object list from the Makefile.
- Dependency signal: menuconfig should not allow the main driver without V4L2 mem2mem and video-device support.
- Compile-test signal: `COMPILE_TEST=y` should allow broad build coverage outside the target architecture families.
