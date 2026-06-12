# Research: sources/linux/drivers/media/platform/amlogic/meson-ge2d/Kconfig

## Purpose

This Kconfig file declares the Amlogic GE2D 2D graphics accelerator V4L2 memory-to-memory driver option. It describes GE2D as a standalone accelerator for color conversion, scaling, BitBLT, and alpha blending, while the implementation in this source subset currently exposes a narrower copy/transform path.

## Important APIs/Data Structures

- `config VIDEO_MESON_GE2D` is a tristate option labeled "Amlogic 2D Graphic Acceleration Unit".
- Dependencies are `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_MESON || COMPILE_TEST`.
- It selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.
- Help text identifies the driver as a V4L2 driver for the GE2D accelerator and supports module builds with `m`.

## Control Flow

- Kconfig exposes the option when V4L2 mem2mem, video device, and architecture/compile-test prerequisites are met.
- Enabling the option causes the Makefile to build `ge2d.o`.
- Selected vb2 DMA-contig and V4L2 mem2mem infrastructure matches the implementation's queue and scheduler usage.

## Dependencies

- Depends on V4L2 memory-to-memory driver support and V4L2 video device core.
- Depends on Meson architecture support or compile-test mode.
- Selects the memory allocator and mem2mem scheduler APIs consumed by `ge2d.c`.

## Integration Points

- Integrates with `sources/linux/drivers/media/platform/amlogic/meson-ge2d/Makefile` through `CONFIG_VIDEO_MESON_GE2D`.
- Supports the platform compatible string `amlogic,axg-ge2d` in the implementation.
- Exposes a `/dev/video*` mem2mem node when hardware resources bind successfully.

## Risks

- The help text mentions scaling and color conversion, but the C file lists several features as missing, so userspace expectations may exceed implemented behavior.
- Compile-test does not cover GE2D hardware register behavior, IRQ completion, or DMA memory compatibility.
- The option does not select reset or regmap infrastructure because those are generally available; resource issues remain runtime failures.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_MESON_GE2D=m` or `y` should build `ge2d.o`.
- Dependency signal: V4L2 mem2mem and vb2 DMA-contig symbols should be selected.
- Runtime signal: a matching DT node with IRQ, reset, clock, and MMIO resource should register a V4L2 mem2mem video device.
