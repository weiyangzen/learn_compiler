# Research: sources/linux/drivers/dma/fsl-edma-common.c

## Purpose
This file implements the shared DMAEngine logic for Freescale/NXP eDMA variants: descriptor allocation and freeing, TCD construction, channel muxing, request enable/disable, residue calculation, pause/resume/terminate behavior, and the common submission path used across multiple SoC-specific wrappers.

## Important APIs/Data Structures
- Completion and request-control helpers: `fsl_edma_tx_chan_handler()`, `fsl_edma_enable_request()`, `fsl_edma_disable_request()`, and `fsl_edma_chan_mux()`.
- Descriptor/resource management: `fsl_edma_free_desc()`, `fsl_edma_alloc_desc()`, `fsl_edma_alloc_chan_resources()`, `fsl_edma_free_chan_resources()`, and `fsl_edma_cleanup_vchan()`.
- Client-facing DMAEngine entry points: `fsl_edma_terminate_all()`, `fsl_edma_pause()`, `fsl_edma_resume()`, `fsl_edma_slave_config()`, `fsl_edma_tx_status()`, `fsl_edma_prep_dma_cyclic()`, `fsl_edma_prep_slave_sg()`, `fsl_edma_prep_memcpy()`, `fsl_edma_issue_pending()`.
- TCD programming helpers: `fsl_edma_get_tcd_attr()`, `fsl_edma_set_tcd_regs()`, `fsl_edma_fill_tcd()`, `fsl_edma_xfer_desc()`, and `fsl_edma_setup_regs()`.

## Control Flow
This file owns the steady-state DMA flow:
1. Channel-resource allocation creates a per-channel TCD DMA pool and optionally requests per-channel TX/ERR IRQs.
2. Prep functions allocate an `fsl_edma_desc` with one or more software TCDs and fill them for cyclic, SG, or memcpy semantics.
3. `fsl_edma_issue_pending()` checks PM state, asks virt-dma whether work is queued, and if the hardware is idle calls `fsl_edma_xfer_desc()`.
4. `fsl_edma_xfer_desc()` selects the next virt-dma descriptor, copies its first TCD into hardware registers, enables the request line, and marks the channel in progress.
5. On completion, `fsl_edma_tx_chan_handler()` either completes a one-shot descriptor or invokes cyclic callbacks, then immediately starts the next queued descriptor if one exists.

There are several variant-specific branches driven by feature flags:
- Split-register versus classic register models.
- 32-bit versus 64-bit TCD width.
- DMAMUX programming versus per-channel mux register programming.
- Power-domain-aware pause/terminate behavior.
- Minor-loop offset programming for multi-fifo or port-window transfers.

## Dependencies
- The shared type and accessor definitions from `fsl-edma-common.h`.
- DMA pool and DMA mapping infrastructure.
- Runtime PM and power-domain APIs.
- Virt-dma queueing semantics for descriptor ownership and completion.

## Integration Points
- Called by IRQ handlers in `fsl-edma-main.c`.
- Exports the DMAEngine entry points that `fsl-edma-main.c` installs into `dma_device`.
- Uses tracepoints declared in `fsl-edma-trace.h` to log TCD programming and MMIO accesses.

## Risks
- Residue calculation reads live TCD registers and retries 64-bit address reads when upper bits change, which is careful but still hardware-sensitive.
- `fsl_edma_issue_pending()` drops submission entirely while suspended; clients must resubmit or invoke issue_pending again after resume.
- Descriptor programming mixes generic and generation-specific requirements such as clearing `DONE` before enabling ESG/ELINK, so regressions can easily be variant-specific.
- `fsl_edma_prep_memcpy()` infers bus width from address alignment. That is pragmatic but assumes alignment reflects a safe transfer width.

## Test/Build Signals
- Build signals include successful linkage with tracepoints, PM runtime, and virt-dma.
- Runtime signals are correct IRQ request/free behavior, working cyclic and SG callbacks, correct residue reports, and correct mux programming for DT-requested channels.
- Tracepoints such as `trace_edma_fill_tcd` are valuable observability signals during bring-up.
