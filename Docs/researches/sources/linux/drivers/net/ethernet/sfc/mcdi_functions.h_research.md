# Research: sources/linux/drivers/net/ethernet/sfc/mcdi_functions.h

## Purpose

`mcdi_functions.h` declares the MCDI datapath-resource helper API implemented by `mcdi_functions.c`. It is the compact interface for VI allocation, event/TX/RX queue probe/init/fini/remove, DMA queue teardown, VI stride decoding, and PF index lookup.

## Important APIs and Data Structures

- VI APIs: `efx_mcdi_alloc_vis()` and `efx_mcdi_free_vis()`.
- Event queue APIs: `efx_mcdi_ev_probe()`, `efx_mcdi_ev_init()`, `efx_mcdi_ev_remove()`, and `efx_mcdi_ev_fini()`.
- TX queue APIs: `efx_mcdi_tx_init()`, `efx_mcdi_tx_remove()`, and `efx_mcdi_tx_fini()`.
- RX queue APIs: `efx_mcdi_rx_probe()`, `efx_mcdi_rx_init()`, `efx_mcdi_rx_remove()`, and `efx_mcdi_rx_fini()`.
- Teardown and metadata helpers: `efx_fini_dmaq()`, `efx_mcdi_window_mode_to_stride()`, and `efx_get_pf_index()`.

## Control Flow

The header describes the staged lifecycle used by callers: probe allocates queue memory, init pushes queue state to firmware, fini asks firmware to tear down queue resources, and remove frees host memory. VI allocation typically precedes queue initialization; DMA queue finalization walks existing queues and waits for flush completion; stride and PF-index helpers are used during capability/probe setup.

## Dependencies

The declarations depend on driver core types such as `struct efx_nic`, `struct efx_channel`, `struct efx_tx_queue`, and `struct efx_rx_queue`, which are supplied by surrounding SFC headers. Implementations depend on the core MCDI RPC API and firmware protocol layouts.

## Integration Points

NIC type setup code can install these functions as datapath management operations for MCDI-backed controllers. Channel allocation and removal code call the EVQ/TXQ/RXQ helpers, reset/teardown code calls `efx_fini_dmaq()`, and probe code uses VI allocation, VI stride conversion, and PF index retrieval.

## Risks

The API has mixed return conventions: most init/probe functions return `int`, but `efx_mcdi_rx_init()` returns `void` despite issuing an MCDI command that can fail. Callers must respect the expected lifecycle ordering or firmware resources and host buffers can diverge. The header does not document lock context or sleeping behavior, but implementations issue MCDI RPCs and may sleep.

## Test and Build Signals

Build signals are simple prototype consistency with `mcdi_functions.c` and all callers. Runtime signals include queue lifecycle tests that follow probe/init/fini/remove ordering, VI allocation failure handling, and final DMA queue flush accounting.
