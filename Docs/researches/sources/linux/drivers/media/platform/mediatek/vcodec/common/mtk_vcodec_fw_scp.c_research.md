# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_scp.c

## Purpose
Implements the SCP firmware backend for the MediaTek vcodec firmware abstraction. It adapts common firmware operations to MediaTek SCP remoteproc, capability, DTCM/DM mapping, and IPI APIs.

## Important APIs/Data Structures
Backend operations include `mtk_vcodec_scp_load_firmware`, `mtk_vcodec_scp_get_vdec_capa`, `mtk_vcodec_scp_get_venc_capa`, `mtk_vcodec_vpu_scp_dm_addr`, `mtk_vcodec_scp_set_ipi_register`, `mtk_vcodec_scp_ipi_send`, and `mtk_vcodec_scp_release`. Public initializer is `mtk_vcodec_fw_scp_init`.

## Control Flow
Initializer resolves the platform device from decoder or encoder private data, gets the SCP handle with `scp_get`, allocates an `mtk_vcodec_fw`, fills type/ops/scp, and returns it. Firmware load boots the SCP remoteproc; IPI registration and send are direct `scp_ipi_*` calls; release calls `scp_put`.

## Dependencies
Includes decoder and encoder private headers and firmware private definitions. It relies on MediaTek SCP APIs, remoteproc boot through `scp_get_rproc`, and SCP capability/mapping helpers.

## Integration Points
Selected by `mtk_vcodec_fw_select` when devicetree indicates SCP. Decoder probe stores it as `fw_handler`; codec instance code uses common wrappers for IPI registration and message sends.

## Risks
If `scp_get` returns NULL, probe defers with `-EPROBE_DEFER`. The initializer accepts only `ENCODER` or `DECODER` use; other values return `-EINVAL`. Release only drops the SCP handle, so devm-managed `fw` memory lives with the platform device.

## Test/Build Signals
Runtime signals include successful SCP handle acquisition, remoteproc boot success, nonzero capability bits from SCP, valid DM mapping, and successful `scp_ipi_register`/`scp_ipi_send` calls.
