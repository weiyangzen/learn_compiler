# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_fw_comp.h

## Purpose
Defines the compression firmware protocol: command IDs, request parameter encodings, state and response structures, and bitfield helpers for deflate, LZ4/LZ4S, and Zstd-oriented QAT compression services.

## Important APIs/data structures
Key enums are `enum icp_qat_fw_comp_cmd_id` and `enum icp_qat_fw_comp_20_cmd_id`. Important structs include `struct icp_qat_fw_comp_req_hdr_cd_pars`, `struct icp_qat_fw_comp_req_params`, `struct icp_qat_fw_xlt_req_params`, `struct icp_qat_fw_comp_cd_hdr`, `struct icp_qat_fw_comp_req`, `struct icp_qat_fw_resp_comp_pars`, `struct icp_qat_fw_comp_state`, and `struct icp_qat_fw_comp_resp`. Crucial macros build session flags and per-request flags, including SOP/EOP, BFINAL, CNV, CRC mode, append-CRC, drop-data, and partial-decompression bits.

## Control flow
The header provides the layout that higher code clones into request templates, patches with buffer addresses and lengths, and then sends to firmware. Firmware responses feed back byte counters, checksum state, status flags, and error codes that upper-level callbacks interpret to decide success, overflow, or translation failure.

## Dependencies
Builds on the generic request/response contract in `icp_qat_fw.h`.

## Integration points
Used directly by `qat_comp_req.h` and indirectly by `qat_comp_algs.c` and QAT compression context builders. Hardware compression CSR helper headers complement this file by constructing service-specific configuration words.

## Risks
Compression semantics are dense: multiple command families, mixed legacy/E2E checksum modes, and CNV-related flags must all match firmware expectations exactly. Any struct packing or flag mismatch can turn into silent data corruption rather than immediate faults.

## Test/build signals
Build signals are successful inline accessors in `qat_comp_req.h` and successful request template construction in compression code. Runtime signals include correct consumed/produced byte counters, meaningful overflow reporting, and stable Zstd/LZ4S behavior.
