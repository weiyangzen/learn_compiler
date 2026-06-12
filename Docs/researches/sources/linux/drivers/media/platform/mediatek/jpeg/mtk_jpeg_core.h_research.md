# Research: sources/linux/drivers/media/platform/mediatek/jpeg/mtk_jpeg_core.h

## Purpose
This header defines the core MediaTek JPEG codec data model shared by the JPEG core and hardware component code. It captures queue formats, context state, device variants, single-core/multi-core hardware state, and per-buffer decode/encode bookkeeping.

## Important APIs/Data Structures
- Constants define driver name, format flags, min/max dimensions, default JPEG buffer size, hardware timeout, EXIF reserve size, and address alignment mask.
- `enum mtk_jpeg_ctx_state` tracks initialized, running, and source-change states.
- `mtk_jpeg_variant` describes per-SoC/per-function driver behavior and callbacks.
- `mtk_jpeg_src_buf` extends vb2 buffers with frame number, bitstream size, parsed decode parameters, and current context.
- `mtk_jpeg_hw_state` and `mtk_jpeg_hw_param` describe per-core scheduling state.
- `mtk_jpegenc_comp_dev` and `mtk_jpegdec_comp_dev` model individual encoder/decoder hardware components.
- `mtk_jpeg_dev` is the top-level V4L2/mem2mem device state.
- `mtk_jpeg_fmt`, `mtk_jpeg_q_data`, and `mtk_jpeg_ctx` define format capabilities, per-queue state, and per-file context state.

## Control Flow
The header has no executable flow, but it defines the state machine and object ownership used by `mtk_jpeg_core.c`: open creates `mtk_jpeg_ctx`, queues use `mtk_jpeg_q_data`, decode parsing fills `mtk_jpeg_src_buf`, and multicore workers reserve component devices through hardware state fields.

## Dependencies
- Linux clock and interrupt APIs.
- V4L2 controls, device, file-handle, and vb2 V4L2 APIs.
- MediaTek JPEG decoder hardware definitions through `mtk_jpeg_dec_hw.h`.

## Integration Points
- Hardware helper files consume component-device and hardware-parameter structures.
- The core consumes `mtk_jpeg_variant` to select callbacks and formats based on OF match data.
- User-visible queue behavior is derived from `mtk_jpeg_fmt` alignment, plane-count, sampling, and format flags.

## Risks
- The variant structure carries many function pointers; a partially initialized variant can fail at probe, open, IRQ, or stream time.
- Multi-core arrays are statically bounded by `MTK_JPEGENC_HW_MAX` and `MTK_JPEGDEC_HW_MAX`, so device-tree child counts must fit these limits.
- Queue dimensions and plane sizes are stored in per-context state and must remain synchronized with parsed JPEG parameters during source-change events.

## Test/Build Signals
- Header compile should be covered by `mtk_jpeg_core.c` and the encoder/decoder hardware objects.
- Variant coverage should include encode, decode, single-core, and multi-core configurations.
- Tests should validate min/max dimension clamping, alignment-derived plane sizes, EXIF payload reserve, and source-change state transitions.
