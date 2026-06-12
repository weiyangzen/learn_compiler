# Research: sources/linux/drivers/s390/scsi/zfcp_fsf.h

## Purpose

`zfcp_fsf.h` defines the zfcp driver's interface to the FCP channel Fibre Channel Support Function protocol. It contains command codes, status codes, feature bits, QTCB wire layouts, status read payloads, diagnostic/statistics structures, block trace payloads, and the CT/ELS request descriptor shared with FC service code.

## Important APIs and Data Structures

Important constants include FSF QTCB commands, QTCB types, protocol statuses, FSF statuses, status qualifier recommendations, link-down reason bits, status read types/subtypes, topology codes, data directions, feature flags, and FC Endpoint Security flags.

The major protocol structures are `struct fsf_status_read_buffer`, `union fsf_prot_status_qual`, `struct fsf_qtcb_prefix`, `struct fsf_qtcb_header`, `struct fsf_qtcb_bottom_io`, `struct fsf_qtcb_bottom_support`, `struct fsf_qtcb_bottom_config`, `struct fsf_qtcb_bottom_port`, `union fsf_qtcb_bottom`, and `struct fsf_qtcb`. Driver-facing helper structures include `struct zfcp_blk_drv_data` and `struct zfcp_fsf_ct_els`.

## Control Flow

The header has no executable control flow, but it defines how FSF commands are encoded and decoded. FSF command functions fill QTCB prefix/header/bottom fields according to these layouts, and response handlers inspect the same status and qualifier fields to decide whether to complete normally, retry, trigger link tests, or escalate to ERP.

## Dependencies

The file depends on Linux PFN and scatterlist types and libfc definitions. Many structures are packed because they represent channel-facing control blocks. The CT/ELS descriptor uses Linux scatterlists for request and response payloads.

## Integration Points

`zfcp_fsf.c` is the main consumer for every status code and QTCB layout in this header. `zfcp_fc.h` embeds `struct zfcp_fsf_ct_els` in FC request objects. `zfcp_diag.h` caches QTCB bottom config and port data. `zfcp_dbf.h` records FSF protocol status and status qualifiers in debug records. `zfcp_def.h` embeds FSF requests that point to QTCBs.

## Risks

These structures mirror hardware/firmware contracts, so field order, packing, endianness, and sizes are critical. Some feature bit values intentionally overlap depending on context, such as measurement and SFP request bits. Adding or changing constants without updating handlers can cause silent misclassification of FSF responses. Packed structures can hide unaligned access risks on architectures where that matters.

## Test and Build Signals

Build signals include successful compilation of all QTCB users and `BUILD_BUG_ON` checks for embedded FCP IU sizes. Runtime signals include hardware accepting QTCB versions, exchange config and port data producing coherent adapter state, status read buffers decoding correctly, and SCSI/FC commands receiving expected FSF statuses. Protocol regression testing should compare QTCB structure sizes and field offsets against the FSF specification used by the target firmware.
