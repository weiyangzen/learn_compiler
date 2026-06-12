# Research: sources/linux/drivers/dma/fsl_raid.c

## Purpose
This file implements the Freescale RAID Engine as a DMAEngine/async_tx provider for XOR, P/Q, and memcpy offload. It manages software descriptor queues, hardware inbound/outbound rings per job ring, interrupt-driven completion, and translation from async_tx operations into RAID Engine compound-frame commands.

## Important APIs/Data Structures
- Queueing/completion primitives: `fsl_re_tx_submit()`, `fsl_re_issue_pending()`, `fsl_re_desc_done()`, `fsl_re_cleanup_descs()`, and `fsl_re_dequeue()`.
- IRQ path: `fsl_re_isr()` handles per-job-ring interrupts and schedules the tasklet that drains outbound completions.
- Descriptor preparation: `fill_cfd_frame()`, `fsl_re_init_desc()`, `fsl_re_chan_alloc_desc()`, `fsl_re_prep_dma_genq()`, `fsl_re_prep_dma_xor()`, `fsl_re_prep_dma_pq()`, and `fsl_re_prep_dma_memcpy()`.
- Resource/lifecycle functions: `fsl_re_alloc_chan_resources()`, `fsl_re_free_chan_resources()`, `fsl_re_chan_probe()`, `fsl_re_probe()`, `fsl_re_remove_chan()`, and `fsl_re_remove()`.
- Runtime objects from the header: `struct fsl_re_drv_private`, `struct fsl_re_chan`, `struct fsl_re_desc`, `struct fsl_re_hw_desc`, and the CDB structs.

## Control Flow
Probe maps the full RAID Engine register region, selects non-DPAA mode, programs the Galois-field polynomial, allocates DMA pools for compound-frame/CDB blocks and hardware ring memory, discovers job queues and job rings from device tree, probes each channel, and registers a DMAEngine device advertising XOR, PQ, and MEMCPY capability.

For a submitted operation:
1. A prep function obtains or allocates an `fsl_re_desc`.
2. It fills a compound-frame block with one CDB frame plus destination and source buffer frames, sets the final bit on the last frame, and initializes the top-level hardware descriptor to point at the frame block.
3. `fsl_re_tx_submit()` assigns a cookie and adds the descriptor to `submit_q`.
4. `fsl_re_issue_pending()` copies as many queued hardware descriptors as ring space allows into the inbound ring and rings the hardware add-job doorbell.
5. On interrupt, `fsl_re_isr()` clears the job-ring interrupt and schedules the tasklet.
6. `fsl_re_dequeue()` inspects outbound-ring slots, matches returned hardware descriptors to `active_q`, marks descriptors complete, invokes callbacks, moves them to `ack_q`, and notifies hardware that outbound jobs were removed.

## Dependencies
- DMAEngine async_tx support via `"dmaengine.h"`.
- OF/platform discovery and IRQ parsing.
- DMA pool and DMA mapping infrastructure.
- Big-endian MMIO helpers for register access.

## Integration Points
- Exposes RAID offload services to Linux async_tx clients rather than to ordinary slave DMA clients.
- Uses device tree compatibles `"fsl,raideng-v1.0"`, `"fsl,raideng-v1.0-job-queue"`, and `"fsl,raideng-v1.0-job-ring"` to discover hardware topology.
- Integrates with the MD/async layer semantics, including continuation flags and PQ-disable-P behavior.

## Risks
- Completion matching is done by comparing returned hardware descriptor address fields against software-active descriptors; corruption or reordering here would mis-complete work.
- Error handling in `fsl_re_isr()` logs the condition but notes there is no upper-layer recovery path beyond restart.
- `fsl_re_free_chan_resources()` assumes all allocated descriptors are back on `free_q`; leaked active/acked descriptors would violate that assumption.
- Some resource cleanup paths in channel probe/remove are thin, so partial-probe failure handling depends on external devm behavior and may leak platform child devices or IRQ state.

## Test/Build Signals
- Build signals include successful compilation with DMAEngine async_tx interfaces and big-endian MMIO helpers.
- Runtime signals are successful ring setup, cookie completion, callback invocation for XOR/PQ/MEMCPY operations, and stable interrupt-driven draining of outbound descriptors.
- Useful failure signals are interrupt error logs, missing outbound/software descriptor matches, exhausted descriptor pools, and excessive outstanding allocations beyond `FSL_RE_MIN_DESCS`.
