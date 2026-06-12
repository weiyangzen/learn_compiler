# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_bl.c

## Purpose
Converts Linux scatterlists into the QAT buffer-list format used by firmware requests, manages DMA mapping for source and destination segments, and frees those mappings after completion.

## Important APIs/data structures
Exports `qat_bl_sgl_to_bufl()` and `qat_bl_free_bufl()`. Internally, `__qat_bl_sgl_to_bufl()` builds `struct qat_alg_buf_list` instances and populates the `struct qat_request_buffs` aggregate defined in `qat_bl.h`.

## Control flow
`qat_bl_sgl_to_bufl()` unwraps optional skip and extra-destination parameters, then `__qat_bl_sgl_to_bufl()` counts SG entries, decides whether to use embedded fixed storage or dynamically allocate a larger buffer list, DMA-maps each segment, DMA-maps the descriptor itself, and optionally constructs a separate output list for out-of-place operations or overflow scratch usage. `qat_bl_free_bufl()` performs the inverse unmapping and frees heap-allocated descriptor lists when the embedded fixed buffers were not used.

## Dependencies
Depends on Linux DMA mapping, scatterlists, NUMA-aware allocation, and QAT device helpers.

## Integration points
Used by symmetric crypto, compression, and potentially other request builders that need firmware SGL descriptors. Compression uses the optional extra-destination buffer for overflow handling.

## Risks
Cleanup is intricate because source and destination may alias, descriptor storage may be embedded or heap-allocated, and skip offsets can trim individual segments. The code assumes SG data are directly addressable with `sg_virt()`, which is valid only for the request shapes the surrounding QAT code permits.

## Test/build signals
Build signals are the successful use of these helpers in multiple algorithm files. Runtime signals include correct handling of in-place and out-of-place requests, no DMA mapping errors, and correct cleanup after completion or submission failure.
