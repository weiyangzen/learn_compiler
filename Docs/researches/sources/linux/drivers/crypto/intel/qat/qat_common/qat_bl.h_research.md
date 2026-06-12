# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_bl.h

## Purpose
Defines the QAT firmware buffer-list layout and the request-local storage used to translate Linux scatterlists into DMA-addressable descriptor chains.

## Important APIs/data structures
Key structures are `struct qat_alg_buf`, `struct qat_alg_buf_list`, `struct qat_alg_fixed_buf_list`, `struct qat_request_buffs`, and `struct qat_sgl_to_bufl_params`. The file also declares `qat_bl_free_bufl()`, `qat_bl_sgl_to_bufl()`, and inline allocation helper `qat_algs_alloc_flags()`.

## Control flow
No direct control flow lives here. The structures encode a dual-mode model where small SG lists fit in fixed embedded storage and larger ones spill to heap-allocated descriptor blocks.

## Dependencies
Depends on Linux crypto, scatterlist, and type headers.

## Integration points
Included by symmetric crypto and compression code, plus the implementation in `qat_bl.c`. The embedded fixed list size `QAT_MAX_BUFF_DESC` directly affects fast-path allocation behavior in those callers.

## Risks
This is a firmware-facing packed structure definition, so alignment and field ordering matter. The static assertion around `buffers` placement is a guard against accidental layout drift, which would otherwise break all QAT SGL submissions.

## Test/build signals
Build signals include the static assertion and successful use from `qat_bl.c`. Runtime confidence comes from correct DMA descriptor interpretation by firmware and stable completion for both small and large SG lists.
