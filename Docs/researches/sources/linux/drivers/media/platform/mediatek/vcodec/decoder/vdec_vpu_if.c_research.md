# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec_vpu_if.c

## Purpose

This file implements the decoder-side firmware communication wrapper for MediaTek VPU/SCP. It registers decoder IPI handlers, sends lifecycle/decode/core/get-param commands, validates acknowledgements against live decoder contexts, maps firmware VSI memory, and abstracts firmware ABI differences for decoder backends.

## Important APIs/Data Structures

- `vpu_dec_init()`, `vpu_dec_start()`, `vpu_dec_end()`, `vpu_dec_deinit()`, `vpu_dec_reset()`, `vpu_dec_core()`, `vpu_dec_core_end()`, and `vpu_dec_get_param()` are the exported decoder firmware operations.
- `vpu_dec_ipi_handler()` is the shared acknowledgement handler for decoder IPI messages.
- `handle_init_ack_msg()` maps the firmware instance/VSI address, records ABI version, and sets `inst_id` for ABI v2 firmware.
- `handle_get_param_msg_ack()` copies firmware-returned picture buffer sizes into `vdec_vpu_inst`.
- `vcodec_vpu_send_msg()` selects the LAT or core IPI id when running `MTK_VDEC_LAT_SINGLE_CORE`, sends through `mtk_vcodec_fw_ipi_send()`, and returns firmware failure status.

## Control Flow

- Init initializes the wait queue, stores the VPU instance in `ctx->vpu_inst`, registers LAT and optionally core IPI IDs, sends `AP_IPIMSG_DEC_INIT`, then validates that `vpu->vsi` was mapped.
- Acknowledgements are delivered to `vpu_dec_ipi_handler()`, which recovers the AP instance from the ack, verifies the instance still belongs to a live context, checks the message range, records status, handles special init/get-param payloads, and marks `signaled`.
- Start and get-param build dedicated payloads with bounded data arrays.
- End, core, core-end, deinit, and reset use the generic `vcodec_send_ap_ipi()` helper with either `inst_addr` or `inst_id` depending on firmware ABI.

## Dependencies

- Uses decoder message ABI definitions from `vdec_ipi_msg.h`.
- Depends on `mtk_vcodec_fw_ipi_register`, `mtk_vcodec_fw_ipi_send`, `mtk_vcodec_fw_map_dm_addr`, and firmware type queries.
- Uses decoder device context lists under `dev_ctx_lock` to validate AP instance pointers in interrupt context.
- Consumes `enum vdec_get_param_type` for get-param acknowledgement handling.

## Integration Points

- Codec backends embed `struct vdec_vpu_inst` and call these functions rather than talking to firmware directly.
- The interrupt handler cooperates with context lifetime by checking `dec_dev->ctx_list` before trusting `ap_inst_addr`.
- Split decode backends use `id` for LAT messages and `core_id` for core messages on relevant hardware.

## Risks

- Ack handling trusts firmware-provided AP instance addresses after list validation; stale or corrupted firmware messages still need careful bounds/range checks.
- ABI version handling supports legacy, version 1, and version 2; unsupported versions deliberately mark failure.
- `vpu_dec_get_param()` always uses `inst_id`, so callers must ensure the firmware path supports the selected ABI.
- `signaled` is set but this wrapper relies on synchronous `mtk_vcodec_fw_ipi_send()` behavior rather than explicitly waiting on `vpu->wq` in this file.

## Test/Build Signals

- Build validates all message payload layouts against the wrapper.
- Runtime init should produce a non-null VSI and acceptable ABI log.
- Decode tests should exercise LAT-only, core, reset, deinit, and get-param messages.
- Fault injection should cover invalid ack IDs, unsupported ABI versions, and context removal while firmware messages arrive.
