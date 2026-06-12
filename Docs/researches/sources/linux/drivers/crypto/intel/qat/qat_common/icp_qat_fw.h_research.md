# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_fw.h

## Purpose
Defines the common firmware request and response envelope shared across QAT services, along with the generic bitfield helpers and status/error encodings used by symmetric, asymmetric, compression, and admin firmware interfaces.

## Important APIs/data structures
Core pieces are `QAT_FIELD_SET()`, `QAT_FIELD_GET()`, `struct icp_qat_fw_comn_req_hdr_cd_pars`, `struct icp_qat_fw_comn_req_mid`, `struct icp_qat_fw_comn_req`, `struct icp_qat_fw_comn_resp_hdr`, and `struct icp_qat_fw_comn_resp`. Important enums identify service types such as `ICP_QAT_FW_COMN_REQ_CPM_FW_PKE`, `..._LA`, and `..._COMP`. Macros build and decode valid bits, CNV bits, pointer/content-descriptor modes, slice chaining IDs, and response status flags.

## Control flow
The header is purely declarative, but it shapes every request lifecycle: callers fill the common header, content-descriptor parameters, opaque cookie, and source/destination addresses; firmware returns the same opaque cookie inside the common response so software can find the original request object and callback state.

## Dependencies
Depends on Linux integer types and on `icp_qat_hw.h` for shared hardware constants used by service-specific descendants.

## Integration points
Included by compression, logic/crypto, admin, and PKE protocol headers. Parsing helpers in files like `qat_comp_req.h`, `qat_algs.c`, and `qat_asym_algs.c` rely directly on these definitions.

## Risks
This header is a contract boundary with firmware, so packing, field order, and bit positions are extremely sensitive. The macro-heavy API is efficient but easy to misuse because many setters operate on raw integers rather than typed wrappers.

## Test/build signals
Successful build of all service-specific protocol headers is the first signal. Runtime validation shows up as correct request routing, meaningful service IDs in responses, and proper error/status decoding in upper-layer callbacks.
