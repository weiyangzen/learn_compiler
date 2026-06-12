# Research: sources/linux/drivers/dma/k3dma.c

## Purpose
`k3dma.c` implements the HiSilicon K3 platform DMA engine. It supports memcpy, slave scatter-gather, and cyclic transfers, manages a pool of physical channels behind virtual DMAengine channels, and exposes the controller through device tree DMA routing.

## Important APIs/Data Structures
- Core objects: `struct k3_dma_dev`, `struct k3_dma_chan`, `struct k3_dma_phy`, and `struct k3_dma_desc_sw`.
- Interrupt and scheduling logic: `k3_dma_int_handler()`, `k3_dma_tasklet()`, and `k3_dma_start_txd()`.
- Descriptor builders: `k3_dma_prep_memcpy()`, `k3_dma_prep_slave_sg()`, and `k3_dma_prep_dma_cyclic()`.
- DMAengine hooks: `k3_dma_issue_pending()`, `k3_dma_tx_status()`, `k3_dma_terminate_all()`, `k3_dma_synchronize()`, `k3_dma_transfer_pause()`, and `k3_dma_transfer_resume()`.
- Probe/remove/PM: `k3_dma_probe()`, `k3_dma_remove()`, `k3_dma_suspend_dev()`, and `k3_dma_resume_dev()`.

## Control Flow
- Probe maps registers, reads channel/request counts from DT, acquires the optional clock, allocates the descriptor DMA pool and channel arrays, enables the engine clock, registers the DMAengine device, and registers an OF DMA controller.
- Virtual channels queue descriptors in `virt-dma`; `issue_pending()` moves channels without physical assignment onto `chan_pending` and schedules the tasklet.
- The tasklet first tries to advance channels whose current descriptor completed, then assigns free physical channels to waiting virtual channels, and finally starts their next transaction.
- Descriptor prep functions split transfers into hardware-sized linked-list items, configure source/destination mode and burst widths from `dma_slave_config`, and submit through `vchan_tx_prep()`.
- The IRQ handler acknowledges terminal-count and error bits, marks completed cyclic periods immediately, and schedules the tasklet for deferred channel management.
- Pause/resume/terminate paths either gate the hardware channel directly or manage queued-but-not-yet-assigned channels in software lists.

## Dependencies
- Uses `virt-dma`, DMAengine, OF DMA controller registration, platform IRQs, tasklets, clocks, and standard MMIO helpers.
- Depends on DT properties `dma-channels`, `dma-requests`, and optionally `dma-channel-mask`.

## Integration Points
- Exposes DMA channels to DT clients through `k3_of_dma_simple_xlate()`.
- DMAengine method table advertises `DMA_SLAVE`, `DMA_MEMCPY`, and `DMA_CYCLIC` capabilities.
- PM hooks disable/enable the engine clock and controller around system sleep.

## Risks
- Physical-channel allocation is tasklet-driven and list-based; races between IRQ completion, issue_pending, and termination paths are the main correctness pressure point.
- Residue accounting reconstructs progress from current LLI and remaining segments, so malformed descriptors or unexpected hardware cursor values can skew reporting.
- Default memcpy configuration silently assumes 64-bit width and burst settings if `device_config` was never called.

## Test/Build Signals
- No built-in self-tests are present; validation is by successful probe, OF DMA registration, and correct interrupt-driven completion behavior.
- Build signals include successful linkage against `virt-dma` and PM/of_dma infrastructure.
- Runtime smoke tests are memcpy, SG slave transfers, cyclic audio-style transfers, and suspend/resume with no active channels.
