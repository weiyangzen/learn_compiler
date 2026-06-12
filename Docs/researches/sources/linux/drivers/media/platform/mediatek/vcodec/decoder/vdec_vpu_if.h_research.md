# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec_vpu_if.h

## Purpose

This header declares the decoder firmware interface object and operations used by MediaTek decoder backends. It describes the per-backend VPU instance state needed to communicate with firmware and retrieve shared VSI information.

## Important APIs/Data Structures

- `struct vdec_vpu_inst` contains IPI IDs, shared VSI pointer, failure/signaled state, legacy firmware instance address, firmware ABI version, ABI-v2 instance id, decoder context, wait queue, handler pointer, codec type, capture type, and returned framebuffer sizes.
- `vpu_dec_init()` initializes firmware-side decoder resources and maps shared state.
- `vpu_dec_start()`, `vpu_dec_end()`, `vpu_dec_core()`, and `vpu_dec_core_end()` drive frame and split-core decode stages.
- `vpu_dec_reset()` flushes/reset firmware state.
- `vpu_dec_deinit()` tears down firmware resources.
- `vpu_dec_get_param()` queries firmware-derived metadata such as framebuffer sizes.

## Control Flow

- Codec backends populate `id`, optional `core_id`, `ctx`, and `codec_type`, then call `vpu_dec_init()`.
- Decode operations send start/end or core/core-end commands as dictated by the backend and hardware architecture.
- Metadata queries are issued after firmware initialization and return through fields in `vdec_vpu_inst`.
- Deinit and reset are used during stream teardown and flush paths.

## Dependencies

- Forward-declares `struct mtk_vcodec_dec_ctx` but relies on implementation-side MediaTek headers for full context definitions.
- Uses `mtk_vcodec_ipi_handler`, wait queues, and firmware abstractions from common MediaTek vcodec code.
- ABI details are defined in `vdec_ipi_msg.h`.

## Integration Points

- Embedded in codec-specific instance structures, for example the VP9 stateless decoder instance.
- Links decoder backends to firmware routing IDs such as LAT and core IPI channels.
- Stores framebuffer-size results that are copied into decoder picture information.

## Risks

- The same object carries both legacy `inst_addr` and ABI-v2 `inst_id`; message construction must choose correctly.
- Backends must not use `vsi` until init acknowledgement has mapped it.
- `fb_sz` contents are only meaningful after successful get-param acknowledgement.
- Lifetime is tied to the owning decoder context and must stay valid while firmware can still acknowledge messages.

## Test/Build Signals

- Build verifies all decoder backends use the declared operations consistently.
- Runtime signals include valid VSI mapping after init, successful reset/deinit on flush/close, and correct framebuffer size propagation after `GET_PARAM_PIC_INFO`.
