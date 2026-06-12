# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/vdec_ipi_msg.h

## Purpose

This header defines the decoder inter-processor message ABI exchanged between the application processor and MediaTek VPU/SCP firmware. It contains message IDs and packed command/acknowledgement payload shapes used by `vdec_vpu_if.c`.

## Important APIs/Data Structures

- `enum vdec_ipi_msgid` assigns AP-to-VPU commands from `AP_IPIMSG_DEC_INIT` through `AP_IPIMSG_DEC_GET_PARAM` and VPU-to-AP acknowledgements from `VPU_IPIMSG_DEC_INIT_ACK` through `VPU_IPIMSG_DEC_GET_PARAM_ACK`.
- `struct vdec_ap_ipi_cmd` is the generic command body for most lifecycle/core messages and carries either a legacy firmware instance address or ABI-v2 instance id.
- `struct vdec_vpu_ipi_ack` is the generic acknowledgement header with status and AP instance address.
- `struct vdec_ap_ipi_init` and `struct vdec_vpu_ipi_init_ack` carry initial AP instance, codec type, firmware instance address, ABI version, and instance id.
- `struct vdec_ap_ipi_dec_start` carries per-frame metadata.
- `struct vdec_ap_ipi_get_param` and `struct vdec_vpu_ipi_get_param_ack` carry parameter query data, including picture buffer sizes.

## Control Flow

- Initialization sends `AP_IPIMSG_DEC_INIT`; firmware replies with `VPU_IPIMSG_DEC_INIT_ACK`, allowing the AP to map VSI memory and record firmware ABI details.
- Frame decode sends `AP_IPIMSG_DEC_START` and later `AP_IPIMSG_DEC_END`.
- Split hardware can issue `AP_IPIMSG_DEC_CORE` and `AP_IPIMSG_DEC_CORE_END` for core-stage work.
- Reset, deinit, and parameter queries use the same command/ack range and are decoded by `vpu_dec_ipi_handler()`.

## Dependencies

- Depends on fixed-width integer types and enum values shared implicitly with firmware.
- Uses `enum vdec_get_param_type` values indirectly through `param_type` in get-param messages.
- Consumed by `vdec_vpu_if.c`; codec-specific backends never construct most of these payloads directly.

## Integration Points

- Bridges AP kernel decoder state to VPU/SCP firmware command handlers.
- Supports two firmware addressing models: legacy `vpu_inst_addr` and ABI-v2 `inst_id`.
- `codec_type` lets one IPI transport carry different decoder formats.

## Risks

- This is an ABI contract; field size, order, enum values, or union interpretation must remain synchronized with firmware.
- The init ack notes that `vdec_abi_version` is invalid for MT8173 VPU firmware, so callers must gate access by firmware type.
- `data` arrays have fixed lengths; callers must validate metadata length before copying.
- Spelling/documentation issues do not affect ABI, but ambiguous comments can mislead future changes.

## Test/Build Signals

- Build validates C structure references from `vdec_vpu_if.c`.
- Runtime init should produce a valid mapped VSI, acceptable ABI version, and no failure status.
- Negative tests should cover unsupported ABI versions, invalid message IDs, and oversized `data` lengths.
