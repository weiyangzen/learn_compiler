# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_comp_req.h

## Purpose
Provides inline helpers that turn prebuilt compression request templates into concrete firmware requests and decode completion metadata from compression responses.

## Important APIs/data structures
Defines `QAT_COMP_REQ_SIZE` and `QAT_COMP_CTX_SIZE`, then exposes `qat_comp_create_req()`, `qat_comp_create_compression_req()`, `qat_comp_create_decompression_req()`, and response accessors such as `qat_comp_get_consumed_ctr()`, `qat_comp_get_produced_ctr()`, `qat_comp_get_opaque()`, `qat_comp_get_cmp_err()`, `qat_comp_get_xlt_err()`, `qat_comp_get_cmp_status()`, `qat_comp_get_xlt_status()`, `qat_comp_get_cmp_cnv_flag()`, and `qat_comp_get_cmp_uncomp_flag()`.

## Control flow
Callers keep one or two `struct icp_qat_fw_comp_req` templates in a context buffer, clone the relevant template into a request, patch in flat addresses, lengths, and opaque cookies, and then later decode the returned `struct icp_qat_fw_comp_resp` with the accessor helpers.

## Dependencies
Depends directly on `icp_qat_fw_comp.h`.

## Integration points
Used heavily by `qat_comp_algs.c` as the only per-request marshalling and response-decoding layer between higher compression logic and the raw firmware protocol.

## Risks
`qat_comp_create_decompression_req()` assumes the decompression template is stored immediately after the compression template in the context buffer, so context layout must stay exactly synchronized with `QAT_COMP_CTX_SIZE`. The helpers are compact and efficient but easy to misuse if callers pass the wrong response type.

## Test/build signals
Build signals are straightforward inline expansion in compression code. Runtime signals are correct produced/consumed counts and reliable status/error decoding in completion callbacks.
