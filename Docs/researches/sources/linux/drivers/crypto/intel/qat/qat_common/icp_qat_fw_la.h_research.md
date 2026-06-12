# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_fw_la.h

## Purpose
Defines the firmware contract for the QAT look-aside crypto service, especially cipher-only, auth-only, and cipher-hash/hash-cipher request templates used by the symmetric algorithm implementation.

## Important APIs/data structures
Key items are `enum icp_qat_fw_la_cmd_id`, `struct icp_qat_fw_la_bulk_req`, `struct icp_qat_fw_cipher_req_hdr_cd_pars`, `struct icp_qat_fw_cipher_auth_req_hdr_cd_pars`, `struct icp_qat_fw_cipher_cd_ctrl_hdr`, and `struct icp_qat_fw_auth_cd_ctrl_hdr`. The file also provides a large set of flag macros for IV representation, protocol type, digest-in-buffer, compare-auth-result, return-auth-result, partial processing, and UCS slice selection.

## Control flow
The header defines the request skeleton that `qat_algs.c` populates. The common header describes the service and command, `cd_pars` point at a content descriptor, `serv_specif_rqpars` hold cipher/auth offsets and lengths, and the control headers encode slice chaining order such as cipher->auth or auth->cipher.

## Dependencies
Depends on `icp_qat_fw.h` for the common envelope and bitfield helpers.

## Integration points
This is the protocol backbone for `qat_algs.c`. The set/get flag helpers are used heavily when constructing AEAD and skcipher sessions and per-request metadata.

## Risks
Slice ordering, IV representation, and auth-result flags are highly coupled to the hardware content descriptor layout. A wrong offset or wrong `NEXT_ID/CURR_ID` chain can produce hard-to-debug crypto failures with apparently valid DMA traffic.

## Test/build signals
Build signals are successful session-template construction in `qat_algs.c`. Runtime confidence comes from successful encrypt/decrypt/authenticate operations and correct interpretation of auth-compare failures through response status bits.
