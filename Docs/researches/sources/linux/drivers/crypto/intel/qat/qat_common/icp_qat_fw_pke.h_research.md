# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_fw_pke.h

## Purpose
Defines the public-key engine firmware request and response layout used for RSA, DH, and similar flat-buffer PKE operations.

## Important APIs/data structures
Key structs are `struct icp_qat_fw_req_hdr_pke_cd_pars`, `struct icp_qat_fw_req_pke_mid`, `struct icp_qat_fw_req_pke_hdr`, `struct icp_qat_fw_pke_request`, `struct icp_qat_fw_resp_pke_hdr`, and `struct icp_qat_fw_pke_resp`. Important helpers are `ICP_QAT_FW_PKE_HDR_VALID_FLAG_SET()` and `ICP_QAT_FW_PKE_RESP_PKE_STAT_GET()`.

## Control flow
Upper-layer asymmetric code fills the request header with a PKE function ID, marks the header valid, points `src_data_addr` and `dest_data_addr` at DMA-mapped flat parameter tables, and sets an opaque cookie. Firmware returns the opaque cookie and a packed response status word that software decodes with the provided macro before completing the Linux crypto request.

## Dependencies
Depends on the generic firmware definitions in `icp_qat_fw.h`.

## Integration points
Consumed directly by `qat_asym_algs.c`, which maps its RSA and DH parameter blocks into the `src_data_addr`/`dest_data_addr` model defined here.

## Risks
The interface assumes flat parameter tables with externally known parameter ordering, so the protocol is compact but unforgiving. Function ID selection and parameter count must stay synchronized with firmware microcode tables or operations will fail or miscompute.

## Test/build signals
Build signals are successful compilation of asymmetric request builders. Runtime signals include valid PKE status extraction and successful RSA/DH completion callbacks using the returned opaque cookie.
