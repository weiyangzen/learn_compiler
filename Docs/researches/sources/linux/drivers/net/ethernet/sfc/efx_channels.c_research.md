# Research: sources/linux/drivers/net/ethernet/sfc/efx_channels.c

## Purpose
Manages SFC interrupt mode selection, MSI/MSI-X resources, event queues, channel allocation/probing/removal, XDP TX queue placement, NAPI polling, IRQ moderation adaptation, and channel start/stop sequencing.

## Important APIs/Data Structures
- Module-level knobs include `efx_interrupt_mode`, `rss_cpus`, `irq_adapt_low_thresh`, and `irq_adapt_high_thresh`.
- Interrupt APIs: `efx_probe_interrupts()`, `efx_remove_interrupts()`, affinity setters, `efx_enable_interrupts()`, and `efx_disable_interrupts()`.
- Event queue APIs: `efx_probe_eventq()`, `efx_init_eventq()`, `efx_start_eventq()`, `efx_stop_eventq()`, `efx_fini_eventq()`, and `efx_remove_eventq()`.
- Channel lifecycle APIs: `efx_init_channels()`, `efx_probe_channels()`, `efx_realloc_channels()`, `efx_set_channels()`, `efx_start_channels()`, `efx_stop_channels()`, and NAPI init/fini helpers.
- `efx_default_channel_type` supplies default channel callbacks.

## Control Flow
Interrupt probing prefers MSI-X, computes desired RSS parallelism, reserves channels for RX/TX/extra/XDP, falls back to MSI or legacy interrupts when needed, and assigns IRQ vectors. Channel probing creates event queues, TX queues, and RX queues in reverse channel order. Start initializes queues, enables event processing/NAPI, and primes RX/TX. NAPI polling processes events until budget, flushes RX, finalizes TX completions, updates moderation, and completes NAPI when work is done. Reallocation copies channel structures, removes old resources, probes replacement channels, and rolls back on failure.

## Dependencies
- Common RX/TX queue helpers from `rx_common.h` and `tx_common.h`.
- NIC hardware operations from `nic.h` and `efx->type`.
- SR-IOV resource checks through `sriov.h` and type callbacks.
- Kernel MSI/MSI-X, CPU topology, NAPI, RFS, and interrupt affinity APIs.

## Integration Points
- Called by PCI probe/remove and open/stop/reset flows in `efx.c` and `efx_common.c`.
- Supplies event queue and NAPI processing for EF100 and EF10 datapaths.
- Exposes ethtool ring resize support through `efx_realloc_channels()`.
- Coordinates XDP TX queues with CPU count and available VIs/vectors.

## Risks
- Channel counts, IRQ vectors, and VI resources are tightly coupled; resource fallback can reduce performance or force borrowed XDP queues.
- Reallocation must preserve old channels until replacements probe successfully to avoid losing a working datapath.
- NAPI/event handling must stop when reset is pending to avoid racing MCDI/event processing.
- IRQ moderation adaptation relies on per-channel scores and hardware timer push callbacks.

## Test/Build Signals
- Build coverage validates channel APIs and optional RFS/SMP/SR-IOV branches.
- Runtime signals include MSI-X fallback logs, IRQ affinity, queue counts from ethtool, NAPI packet processing, XDP_TX/XDP_REDIRECT behavior, and successful ring resize rollback under failure injection.
