# Research: sources/linux/drivers/net/ethernet/freescale/enetc/ntmp_private.h

## Purpose

This header defines private NETC Table Management Protocol (NTMP) command buffer and response buffer layouts for the ENETC/NETC driver family. It is a data-contract file rather than executable driver logic: it gives the command buffer descriptor ring constants, request/response header formats, common NTMP request fragments, and table-specific payload wrappers for MAC address filter and RSS table operations.

## Important APIs/data structures

- `union netc_cbd` overlays an NTMP command buffer descriptor as either a request header (`req_hdr`) or response header (`resp_hdr`). The request side carries DMA address, packed request/response lengths, command bits, access method, table id, version/CCI/RR flags, and NPF. The response side exposes matched-count and packed error/RR status fields.
- Length and flag helpers use `GENMASK`, `BIT`, and `FIELD_PREP`: `NTMP_LEN(req, resp)`, `NTMP_CMD_*`, `NTMP_AM_*`, `NTMP_HDR_VER2`, `NTMP_TBLV_QACT(v, a)`, and response error masks.
- `struct ntmp_cmn_req_data`, `struct ntmp_cmn_resp_query`, and `struct ntmp_req_by_eid` are reusable leading payload pieces for table commands.
- `struct maft_req_add`, `struct maft_resp_query`, and `struct rsst_req_update` specialize the generic NTMP payloads around `maft_keye_data`, `maft_cfge_data`, and a flexible RSS group array.

## Control flow

There is no runtime control flow in this header. The intended flow in users is: allocate/fill an NTMP request data buffer, populate a `netc_cbd.req_hdr` with DMA address, sizes, command, access method, table id, version, and flags, submit it to the NETC CBDR, then interpret `netc_cbd.resp_hdr` and any response payload using these packed structures.

## Dependencies

- Includes `<linux/bitfield.h>` for bitfield packing helpers.
- Includes `<linux/fsl/ntmp.h>` for public NTMP table payload types such as `maft_keye_data` and `maft_cfge_data`.
- Uses Linux fixed-endian integer types (`__le16`, `__le32`, `__le64`) and packed bit masks expected by hardware/firmware.

## Integration points

- Integrates with ENETC/NETC code that owns command buffer descriptor rings (`NETC_CBDR_BD_NUM`, `NETC_CBDRCIR_INDEX`, `NETC_CBDRCIR_SBE`, `NETC_CBDR_CLEAN_WORK`).
- Bridges public NTMP table definitions from `<linux/fsl/ntmp.h>` to driver-private descriptor and payload layouts.
- Table-specific structs indicate known consumers for MAC Address Filter Table add/query and RSS Table update operations.

## Risks

- Endianness is part of the ABI: fields are declared little-endian and must be populated with CPU-to-little-endian conversion by callers where needed.
- The packed length fields have asymmetric widths (`NTMP_REQ_LEN` is bits 31:20, `NTMP_RESP_LEN` is bits 19:0); oversized buffers can silently truncate if callers do not validate before using `NTMP_LEN`.
- `struct rsst_req_update` uses a flexible array and therefore depends on callers allocating enough trailing storage for RSS groups.
- Command and access method masks are simple constants; invalid combinations can only be caught by the hardware/firmware response path.

## Test/build signals

- Header-only compile signal: users must compile with `linux/fsl/ntmp.h` available and with the expected public table payload types.
- Static validation should focus on `sizeof(union netc_cbd)` and offsets matching hardware documentation, because any layout drift changes DMA-visible command descriptors.
- Runtime signals are NTMP response `NTMP_RESP_ERROR`, `NTMP_RESP_RR`, and descriptor ring producer/consumer status; this file does not log or assert by itself.
