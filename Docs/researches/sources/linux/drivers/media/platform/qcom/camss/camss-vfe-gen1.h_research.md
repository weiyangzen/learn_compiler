# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-gen1.h

## Purpose

This header defines the generation-1 VFE hardware callback contract and exported helper APIs used by older CAMSS VFE implementations. It separates common gen1 streaming logic from SoC/register-specific programming functions.

## Important APIs/Data Structures

- `struct vfe_hw_ops_gen1` is a callback table for bus routing, write-master programming, IRQ control, CAMIF configuration, scaling/cropping/demux setup, QoS, halt, and ping/pong address/status access.
- `vfe_calc_interp_reso()` maps an input/output scaling ratio to the interpolation mode expected by gen1 scaler programming.
- `vfe_gen1_enable()`, `vfe_gen1_disable()`, and `vfe_gen1_halt()` are common control entry points.
- `vfe_word_per_line()` calculates hardware word counts for selected V4L2 YUV formats.
- `vfe_isr_ops_gen1` and `vfe_video_ops_gen1` export common ISR and video queue operations.

## Control Flow

Concrete VFE hardware files populate a `struct vfe_hw_ops_gen1` with register-level functions, store it in `vfe->ops_gen1`, and then delegate line enable/disable/halt and vb2 queue handling to the common gen1 implementation. The common implementation calls these callbacks in a fixed order: reserve/configure WMs, configure RDI or PIX path, program buffer addresses and frame-drop registers, issue register updates, and later disable or halt the block.

## Dependencies

The header includes `camss-vfe.h` for `struct vfe_device`, `struct vfe_line`, `struct vfe_output`, `struct vfe_isr_ops`, and `struct camss_video_ops` declarations. It also depends on V4L2 multi-planar format types through callback signatures such as `wm_line_based()`.

## Integration Points

The `vfe_hw_ops_gen1` table is the bridge between shared gen1 behavior in `camss-vfe-gen1.c` and per-hardware VFE register files. The exported ISR/video ops are installed into `struct vfe_device` so the generic VFE and video layers can call into gen1 behavior through uniform `vfe_hw_ops` and `camss_video_ops` interfaces.

## Risks

Callback ordering and completeness are critical: missing or incorrectly implemented callbacks can leave bus routing, CAMIF, IRQs, or WMs partially configured. The interpolation helper uses integer division, so callers must avoid zero output sizes and understand the coarse ratio buckets. The header comments include a mislabeled halt comment mentioning `vfe_gen1_enable`, which is harmless for build but can confuse maintainers.

## Test/Build Signals

Build signals come from all gen1 hardware files compiling against this callback table without signature drift. Runtime coverage is provided by stream-on/off, halt, scaling/cropping, and WM interrupt handling on gen1 CAMSS platforms, with no unresolved callback crashes or format-dependent word-count errors.
