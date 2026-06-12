# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw.c

## Purpose
Provides the transport-independent firmware wrapper for MediaTek vcodec. It selects VPU or SCP backend implementations and exports small pass-through helpers for firmware load, capability queries, DM address mapping, IPI registration/send, release, and type reporting.

## Important APIs/Data Structures
Exports `mtk_vcodec_fw_select`, `mtk_vcodec_fw_release`, `mtk_vcodec_fw_load_firmware`, `mtk_vcodec_fw_get_vdec_capa`, `mtk_vcodec_fw_get_venc_capa`, `mtk_vcodec_fw_map_dm_addr`, `mtk_vcodec_fw_ipi_register`, `mtk_vcodec_fw_ipi_send`, and `mtk_vcodec_fw_get_type`.

## Control Flow
`mtk_vcodec_fw_select` derives the platform device from an encoder or decoder private pointer, switches on requested firmware type, and calls the compiled backend initializer. All other functions dereference `fw->ops` and forward to the backend.

## Dependencies
Includes decoder and encoder driver-private headers plus `mtk_vcodec_fw_priv.h`. Backend availability is controlled by inline stubs in the private header when VPU or SCP support is not compiled.

## Integration Points
Decoder probe chooses VPU or SCP from devicetree properties and stores the returned `fw_handler`. Open loads firmware and queries decoder capability. Codec interface files use the exported IPI wrappers for firmware messages.

## Risks
The wrapper assumes a non-NULL `fw` with valid `ops`; callers must not pass failed `ERR_PTR` values. The generic `priv` pointer is interpreted by `fw_use`, so mismatching use and object type would corrupt access. Unsupported firmware types return `-EINVAL` after logging through the selected platform device.

## Test/Build Signals
Build signals are exported symbols available to decoder/encoder objects. Runtime signals include successful `mtk_vcodec_fw_select`, firmware load success, nonzero capability bitmasks, and IPI registration/send success.
