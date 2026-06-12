# Research: sources/linux/drivers/crypto/cavium/cpt/request_manager.h

## Purpose
- Defines the generic CPT VF request-manager interface shared between the crypto front-end and the VF submission engine.

## Important APIs/Data Structures
- Constants encode queue thresholds and SG limits such as `PENDING_THOLD`, `MAX_SG_IN_CNT`, and `MAX_SG_OUT_CNT`.
- `union ctrl_info` and `union opcode_info` describe the top-level control and opcode words supplied by callers.
- `struct cptvf_request`, `struct buf_ptr`, and `struct cpt_request_info` form the public request contract.
- `struct sglist_component`, `struct cpt_info_buffer`, `union vq_cmd_word0`, `union vq_cmd_word3`, and `struct cpt_vq_command` are the submission-side internal formats.
- Declares `process_request()` and `vq_post_process()`.

## Control Flow
- Header-only; it does not execute logic itself.
- The file separates caller-visible request description (`cpt_request_info`) from the request-manager’s internal DMA bookkeeping (`cpt_info_buffer`).

## Dependencies
- Includes `cpt_common.h` and refers to `struct cpt_vf` from `cptvf.h` indirectly.

## Integration Points
- `cptvf_algs.c` fills `struct cpt_request_info`.
- `cptvf_reqmanager.c` consumes that structure, allocates `struct cpt_info_buffer`, and emits `struct cpt_vq_command`.

## Risks
- SG count limits are enforced later at runtime, not by type design.
- The request struct exposes raw buffer pointers plus callback pointers, so misuse by future callers could easily violate DMA or lifetime assumptions.

## Test/Build Signals
- Build signal: both the crypto producer and request-manager consumer compile against the same shared contract.
- Runtime signal: request submission correctness depends on these control fields and buffer arrays matching hardware expectations.
