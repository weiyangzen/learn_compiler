# Research: sources/linux/drivers/dma/ti/k3-udma-glue.c

## Purpose
This file implements the exported "glue" layer that lets TI peripheral drivers allocate and operate K3 UDMA, BCDMA, and PKTDMA packet-oriented channels without going through the generic DMAengine request path. It translates device-tree DMA specifiers or explicit PSI-L thread IDs into configured TX channels, RX channels, and RX flows, then exposes helpers for ring push/pop, enable/disable, teardown, and DMA-address conversion for CPPI5 descriptors.

## Important APIs and Data Structures
- `struct k3_udma_glue_common` stores the shared per-channel context: Linux device pointers, backing `struct udma_dev`, TI-SCI resource manager handle, ring accelerator handle, PSI-L source/destination thread IDs, descriptor format settings, address-space selection, and the endpoint configuration returned by `psil_get_ep_config()`.
- `struct k3_udma_glue_tx_channel` adds TX-specific state: reserved `udma_tchan`, TX/TXCQ rings, packet quota accounting via `atomic_t free_pkts`, IRQ number, flow ID, and TI-SCI TX configuration knobs such as pause-on-error and PS/EPIB filtering.
- `struct k3_udma_glue_rx_channel` models an RX-side channel or remote-flow container. It tracks the reserved `udma_rchan`, whether Linux owns the hardware channel, the base RX flow ID, number of flows, flow readiness, and whether a single FDQ is shared.
- `struct k3_udma_glue_rx_flow` stores per-flow reserved `udma_rflow`, RX ring, RX free-descriptor queue, and IRQ number.
- Device-tree parsing helpers:
  - `of_k3_udma_glue_parse()`
  - `of_k3_udma_glue_parse_chn()`
  - `of_k3_udma_glue_parse_chn_by_id()`
  These connect the glue object to a `udma_dev`, ringacc instance, TI-SCI ops, and PSI-L endpoint metadata.
- Channel lifecycle APIs exported to clients include:
  - TX: `k3_udma_glue_request_tx_chn*()`, `k3_udma_glue_enable_tx_chn()`, `k3_udma_glue_disable_tx_chn()`, `k3_udma_glue_tdown_tx_chn()`, `k3_udma_glue_push_tx_chn()`, `k3_udma_glue_pop_tx_chn()`, `k3_udma_glue_reset_tx_chn()`, `k3_udma_glue_release_tx_chn()`
  - RX: `k3_udma_glue_request_rx_chn()`, `k3_udma_glue_request_remote_rx_chn_for_thread_id()`, `k3_udma_glue_rx_flow_init()`, `k3_udma_glue_enable_rx_chn()`, `k3_udma_glue_disable_rx_chn()`, `k3_udma_glue_tdown_rx_chn()`, `k3_udma_glue_push_rx_chn()`, `k3_udma_glue_pop_rx_chn()`, `k3_udma_glue_reset_rx_chn()`, `k3_udma_glue_release_rx_chn()`

## Control Flow
- Setup starts with `of_k3_udma_glue_parse_chn()` or `of_k3_udma_glue_parse_chn_by_id()`. These validate whether the thread ID direction matches TX or RX, resolve the target UDMA device through `of_xudma_dev_get()`, and load PSI-L endpoint properties such as packet mode metadata requirements and mapped channel IDs.
- TX allocation flows through `k3_udma_glue_request_tx_chn_common()`:
  - calculate host-descriptor size with `cppi5_hdesc_calc_size()`
  - reserve a TX channel with `xudma_tchan_get()`
  - register a child `chan_dev` device, making PKTDMA channels optionally DMA-coherent for special ASEL values
  - allocate and configure TX/TXCQ rings through ringacc
  - derive the source PSI-L thread from the UDMA PSIL base plus the allocated channel ID
  - program TI-SCI TX channel attributes with `k3_udma_glue_cfg_tx_chn()`
- TX runtime uses `k3_udma_glue_push_tx_chn()` to consume a free-packet credit, stamp the return-policy queue in the CPPI5 host descriptor, and push the descriptor DMA address to the TX ring. Completions are drained with `k3_udma_glue_pop_tx_chn()`, which pops from TXCQ and restores the packet credit.
- TX activation pairs PSI-L threads using `xudma_navss_psil_pair()` and then enables peer/runtime bits in the TCHAN runtime registers. Teardown sets the TDOWN bit and optionally polls until the enable bit clears or a timeout expires.
- RX allocation has two modes:
  - local RX channels via `k3_udma_glue_request_rx_chn_priv()`, which reserve an `rchan`, optionally allocate GP flow ranges, configure the RX channel via TI-SCI, and optionally instantiate the default flow immediately
  - remote RX handling via `k3_udma_glue_request_remote_rx_chn*()`, where Linux does not own the hardware RX channel and only manages explicit flows/rings
- RX flow setup in `k3_udma_glue_cfg_rx_flow()`:
  - reserve the flow with `xudma_rflow_get()`
  - choose ring IDs differently for PKTDMA versus other DMA types
  - allocate/configure RX and RXFDQ rings
  - build a TI-SCI flow configuration that advertises EPIB/PS data presence, error handling, destination queue, tag selection, and FDQ queues
- RX activation for locally owned channels pairs PSI-L, enables the RCHAN runtime register, then enables the peer side. Remote flows are enabled and disabled by reprogramming their destination and FDQ queue numbers via TI-SCI without touching the RX channel runtime.

## Dependencies
- Linux kernel subsystems: device model, module init, OF parsing, DMA mapping, atomic operations, delays, and I/O helpers.
- TI K3 platform pieces:
  - ring accelerator API from `linux/soc/ti/k3-ringacc.h`
  - CPPI5 descriptor helpers from `linux/dma/ti-cppi5.h`
  - public glue declarations from `linux/dma/k3-udma-glue.h`
  - private UDMA helper exports from `k3-udma.h`
  - PSI-L endpoint metadata from `k3-psil-priv.h`
- Firmware integration depends on `struct udma_tisci_rm` and its `tisci_udmap_ops` for channel and flow programming.

## Integration Points
- Peripheral drivers call these exported symbols directly instead of using generic DMAengine preparation paths.
- The file depends on the internal resource and register access helpers exported by `k3-udma-private.c` and declared in `k3-udma.h`, especially resource reservation, PSI-L pair/unpair, runtime register access, and PKTDMA IRQ lookup helpers.
- It integrates with the K3 ring accelerator by allocating rings that are semantically tied to TX queues, completion queues, RX queues, and FDQs.
- It registers a lightweight device class, `k3_udma_glue_chan`, for child channel devices so PKTDMA channels can expose per-channel DMA-coherency behavior.

## Risks
- The code mixes several hardware families with subtly different semantics. PKTDMA uses mapped channels, explicit flow ranges, and MSI-based IRQ lookup, while classic UDMA/BCDMA rely more heavily on ring IRQs and differently constrained address-selection fields.
- Teardown is timeout-based (`K3_UDMAX_TDOWN_TIMEOUT_US`), so wedged hardware or stale firmware state can leave channels partially active.
- RX GP-flow lifetime is fragile: flows may be reserved dynamically and must be released in the correct order, while shared-FDQ mode avoids resetting the same FDQ more than once.
- Address translation helpers set or clear upper address bits based on `atype_asel`; misuse could hand CPPI5 descriptors an invalid bus-visible address.
- Remote RX flow management intentionally programs `TI_SCI_RESOURCE_NULL` queue IDs during disable; consumers must not assume descriptors are drained automatically by that step.

## Test/Build Signals
- The file is built as part of the TI K3 DMA support and exports GPL symbols, so link-time correctness depends on the core UDMA driver providing the private helper symbols.
- Strong runtime signals are debug dumps of TX/RX runtime registers, explicit `dev_err()` logging on TI-SCI, ring, PSI-L, or timeout failures, and IRQ-number validation returning `-ENXIO`.
- No standalone tests exist in this file; correctness is inferred from successful channel allocation, ring setup, and firmware programming during probe-time or client-driver initialization.
