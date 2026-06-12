# Research: sources/linux/drivers/crypto/marvell/octeontx2/cn10k_cpt.c

## Purpose
Provides CN10K-specific CPT hardware helpers layered on top of the broader OcteonTX2 CPT code. It selects hardware operation tables, implements LMTST-based command submission, allocates LMTLINE memory, and manages CN10K errata-related hardware context buffers.

## Important APIs/Data Structures
- `struct cpt_hw_ops otx2_hw_ops` and `cn10k_hw_ops` define the per-platform send/completion behavior.
- `cn10k_cpt_send_cmd()` sends instructions using the CN10K LMTST path.
- `cn10k_cptpf_lmtst_init()` and `cn10k_cptvf_lmtst_init()` allocate and register LMTLINE backing memory for PF and VF logical-function sets.
- `cn10k_cpt_hw_ctx_init()`, `cn10k_cpt_hw_ctx_set()`, `cn10k_cpt_hw_ctx_clear()`, and `cn10k_cpt_ctx_flush()` manage the errata-aware hardware context buffer path.
- `cptvf_hw_ops_get()` picks the correct ops table for a VF.

## Control Flow
- At PF/VF initialization time, capability flags determine whether the legacy `otx2_hw_ops` or the CN10K `cn10k_hw_ops` table is installed.
- If LMTST is supported, allocation helpers reserve aligned DMA memory, then `otx2_cpt_lmtst_tbl_setup_msg()` publishes it through mailbox setup.
- Request submission through `cn10k_cpt_send_cmd()` copies the instruction into the selected LMTLINE, enforces DMA ordering, and flushes with `cn10k_lmt_flush()`.
- For CN10KA A0/A1 errata, context init allocates a DMA-mapped hardware context header, and clear/flush functions invalidate it when the request lifecycle is done.

## Dependencies
- Depends on OcteonTX2 PF/VF/LF state headers, `otx2_cpt_common.h`, and the SoC-specific `asm.h` LMT helpers.
- Uses mailbox setup helpers declared elsewhere in the OcteonTX2 CPT stack.

## Integration Points
- Supplies the hardware-op callbacks used by the rest of the OcteonTX2 CPT data path.
- Bridges PF/VF bring-up to AF mailbox table programming for LMTST setup.
- Exports symbols for use across the common, PF, and VF objects.

## Risks
- LMTLINE alignment and size calculations are hardware-specific; errors would break command submission in ways that look like silent queue hangs.
- The errata path uses a tagged DMA address bit (`BIT_ULL(60)`), so misuse outside the intended platform filter could corrupt context semantics.
- `cn10k_cpt_ctx_flush()` assumes a VF-style `pci_get_drvdata()` layout when locating LF state, which is coupling that must remain true.

## Test/Build Signals
- Build signal: exported symbols are part of the shared OcteonTX2 common object.
- Runtime signals include successful LMTST table setup, working command submission on CN10K, and clean context allocation/flush behavior on errata-affected parts.
