# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_if.h

## Purpose

This header defines the public decoder interface used inside the MediaTek V4L2 decoder driver. It declares framebuffer status values, parameter query types, backend vtable symbols, and wrapper functions implemented by `vdec_drv_if.c`.

## Important APIs/Data Structures

- `enum vdec_fb_status` defines framebuffer state bits: normal, displayable, and free.
- `enum vdec_get_param_type` defines query selectors for display/free frame buffers, picture info, crop info, and DPB size.
- `struct vdec_fb_node` links `struct vdec_fb *` entries into backend-managed lists.
- Extern backend tables declare the available codec implementations: H.264, H.264 slice, multi-slice, VP8, VP9, VP9 stateless LAT, HEVC, and AV1.
- `vdec_if_init`, `vdec_if_decode`, `vdec_if_get_param`, and `vdec_if_deinit` are the frontend-callable dispatch APIs.

## Control Flow

- Frontend code initializes a stream with `vdec_if_init(ctx, fourcc)`.
- Decode work is submitted with `vdec_if_decode()`, with `bs == NULL` carrying flush semantics.
- Metadata requests call `vdec_if_get_param()` with one of the enum selectors.
- Cleanup calls `vdec_if_deinit()`, after which returned backend-owned buffers must no longer be assumed valid.

## Dependencies

- Includes `mtk_vcodec_dec.h` for decoder context, memory, and framebuffer definitions.
- Depends on codec backend files exporting the declared `struct vdec_common_if` instances.
- The parameter enum is consumed by VPU message code for firmware-side picture-info queries.

## Integration Points

- Used by V4L2 decoder frontend paths and by codec backend implementations that need shared enum or framebuffer definitions.
- Connects frontend fourcc negotiation to codec-specific backend tables.
- Documents ownership caveats for returned display/free framebuffers: callers do not own them and they remain valid only before deinit.

## Risks

- The query enum is shared with firmware-facing code; changing order or meaning can break AP/VPU compatibility.
- Extern declarations hide compile-time availability until link time if a backend is omitted from the build.
- Framebuffer status bits are simple flags and require consistent backend list management to avoid double display/free transitions.

## Test/Build Signals

- Successful link verifies all declared backend tables needed by the build are present.
- Decoder API tests should cover init/decode/query/deinit sequencing and `bs == NULL` flush behavior.
- DPB, crop, and picture-info queries should be tested for each backend that claims support.
