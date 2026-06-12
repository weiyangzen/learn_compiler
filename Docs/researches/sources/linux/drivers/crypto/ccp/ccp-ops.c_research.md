# Research: sources/linux/drivers/crypto/ccp/ccp-ops.c

## Purpose
Implements the CCP command execution layer that translates generic `struct ccp_cmd` requests into engine-specific hardware operations. This file is the operational core for AES, XTS-AES, 3DES, SHA, RSA, passthrough, and ECC requests, including scatterlist walking, DMA staging, local storage block management, and per-engine completion handling.

## Important APIs/Data Structures
- `ccp_run_cmd()` is the public dispatcher used by queue code to execute one `struct ccp_cmd`.
- Workarea helpers such as `ccp_init_sg_workarea()`, `ccp_init_dm_workarea()`, `ccp_set_dm_area()`, and `ccp_copy_to_sb()/ccp_copy_from_sb()` abstract DMA pools, bounce buffers, and CCP storage blocks.
- `struct ccp_data` and `struct ccp_op` carry prepared source/destination spans and the low-level engine descriptor state passed to `cmd_q->ccp->vdata->perform->*()` callbacks.
- Static SHA initial-state tables (`ccp_sha*_init`) and `CCP_NEW_JOBID()` encode hardware-specific initial context and job tagging behavior.

## Control Flow
- Every engine path begins with strict parameter validation: key sizes, IV sizes, block alignment, scatterlist presence, and hardware generation capability.
- The common pattern is: allocate DMA/local-storage workareas, copy keys/contexts into CCP storage blocks, prepare source and destination slices with `ccp_prepare_data()`, submit one or more hardware ops via the `perform` vtable, then reclaim/serialize context or output back to caller buffers.
- AES has three major flows: regular AES (`ccp_run_aes_cmd()`), CMAC (`ccp_run_aes_cmac_cmd()`), and GCM (`ccp_run_aes_gcm_cmd()`), with GCM split into GHASH(AAD), GCTR(payload), and final tag computation or verification.
- SHA supports incremental and final hashing, special-cases zero-length messages on CCPv3, and recursively invokes itself to implement HMAC finalization when `opad` is provided.
- RSA and ECC convert big-endian caller buffers into fixed-length little-endian firmware/hardware buffers, perform a single engine invocation, then reverse-copy results back.

## Dependencies
- Relies on `ccp-dev.h` definitions for queue state, storage block allocation, engine enums, and the `perform` vtable.
- Uses Linux crypto and scatterlist helpers such as `scatterwalk_map_and_copy()`, `crypto_memneq()`, `sg_nents_for_len()`, and DMA mapping APIs.
- Hardware generation differences are keyed off `cmd_q->ccp->vdata->version`, `rsamax`, and the per-engine method pointers.

## Integration Points
- Called from the CCP queue/scheduler layer through `ccp_run_cmd()`.
- Consumes preallocated queue resources such as `cmd_q->sb_key`, `cmd_q->sb_ctx`, `cmd_q->dma_pool`, and error/status fields.
- Returns engine-specific faults through `cmd->engine_error = cmd_q->cmd_error`, which higher layers can surface to crypto API callers.

## Risks
- This file is heavy on endianness, padding, and block-size assumptions; mistakes here would silently corrupt cryptographic results.
- In-place detection uses `sg_virt(src) == sg_virt(dst)`, which depends on scatterlist layout assumptions rather than deep alias analysis.
- The code has many multi-stage cleanup paths; resource leaks or stale DMA mappings are most likely to appear on uncommon error exits.
- Hardware-version branches materially change key/context layout, especially for XTS, SHA, and RSA.

## Test/Build Signals
- Build-time assertions (`BUILD_BUG_ON`) protect storage-block sizing and layout assumptions.
- The file compiles only as part of the SP/CCP driver stack and depends on enabled engine methods in the CCP `perform` table.
- The breadth of switch coverage in `ccp_run_cmd()` is a signal that regression testing should include at least one command path per engine and per relevant hardware generation.
