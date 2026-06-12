# Research: sources/linux/drivers/crypto/caam/sg_sw_qm.h

## Purpose
- Provides inline helpers that translate Linux DMA-mapped scatterlists into classic QMan `qm_sg_entry` tables for CAAM queue-interface paths.

## Important APIs/Data Structures
- `__dma_to_qm_sg()` fills address, offset, and basic metadata for one `qm_sg_entry`.
- `dma_to_qm_sg_one()`, `dma_to_qm_sg_one_last()`, and the `_ext` variants set length and final/extension flags.
- `sg_to_qm_sg()` and `sg_to_qm_sg_last()` walk a Linux `scatterlist` and emit hardware SG entries.

## Control Flow
- Header-only helpers operate in a simple loop: compute `ent_len`, emit one entry, advance with `sg_next()`, and stop when the requested byte count is exhausted.
- The “last” helper reuses the generic walker, then marks only the final entry complete.

## Dependencies
- Uses QMan definitions from `<soc/fsl/qman.h>` and CAAM register helpers from `regs.h`.
- Assumes standard scatterlist DMA helpers such as `sg_dma_address()` and `sg_dma_len()` have already been applied by the caller.

## Integration Points
- Intended for CAAM paths that submit frames through the older DPAA/QMan queue interface.
- Encodes the SG format expected by hardware-facing enqueue code elsewhere in the CAAM subtree.

## Risks
- The scatterlist must already be DMA mapped; this file does not perform mapping or unmapping.
- Callers must choose the correct helper for final-entry handling, or hardware may continue parsing past the intended buffer chain.

## Test/Build Signals
- Build signal: inclusion succeeds only when DPAA/QMan support is available.
- Runtime signal: correct SG emission is observable through successful CAAM queue-interface encryption/hash requests and the absence of DMA faults.
