# Research: sources/linux/drivers/crypto/caam/sg_sw_qm2.h

## Purpose
- Implements the DPAA2 variant of CAAM scatter/gather conversion, translating Linux scatterlists into `dpaa2_sg_entry` arrays.

## Important APIs/Data Structures
- `dma_to_qm_sg_one()` programs address, format, final flag, length, BPID, and offset for one `dpaa2_sg_entry`.
- `sg_to_qm_sg()` iterates a scatterlist and writes one DPAA2 SG entry per consumed segment.
- `sg_to_qm_sg_last()` marks the last emitted entry final.

## Control Flow
- The file is header-only and follows the same walker pattern as the legacy QMan helper: loop until `len` bytes are described, using `min_t()` to clip the last segment.
- Finalization is explicit and occurs only in `sg_to_qm_sg_last()`.

## Dependencies
- Depends on `<soc/fsl/dpaa2-fd.h>` for `dpaa2_sg_entry` accessors and enum values.
- Uses Linux scatterlist DMA state supplied by the caller.

## Integration Points
- Shared by CAAM codepaths that target the newer DPAA2 queueing model.
- Also included by `sg_sw_sec4.h` when SEC4 SG tables are overlaid with DPAA2 SG entries.

## Risks
- Like the QMan helper, it assumes DMA mapping is already valid and byte counts are accurate.
- Any mismatch between CAAM’s expected SEC4 layout and the DPAA2 SG overlay would surface here because the helpers write raw hardware fields.

## Test/Build Signals
- Build signal: this header compiles only when DPAA2 frame descriptor support is present.
- Runtime signal: DPAA2-backed CAAM requests should complete without SG parse or DMA errors if these helpers describe the buffers correctly.
