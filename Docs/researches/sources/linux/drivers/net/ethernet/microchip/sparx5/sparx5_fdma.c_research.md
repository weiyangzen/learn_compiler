# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_fdma.c

## Purpose
This file implements the common Sparx5 FDMA extraction and injection path. It allocates descriptor rings and contiguous data buffers, activates/deactivates RX and TX channels, handles FDMA interrupts, polls received frames through NAPI, injects transmitted skbs, configures CPU-port injection/extraction mode, and provides shared start/stop/reload helpers also reused by LAN969x.

## Important APIs/Data Structures
- `sparx5_fdma_init()` and `sparx5_fdma_deinit()` allocate and free common FDMA resources.
- `sparx5_fdma_start()` and `sparx5_fdma_stop()` register/enable NAPI and activate/deactivate channels.
- `sparx5_fdma_handler()` handles DB and error interrupts.
- `sparx5_fdma_napi_callback()` processes received frames and recycles descriptors.
- `sparx5_fdma_xmit()` writes IFH and skb payload into TX FDMA buffers.
- `sparx5_fdma_injection_mode()` configures QS/ASM/QFWD/DSM/HSCH CPU-port behavior for FDMA mode.

## Control Flow
Initialization resets FDMA, configures ACP caching, switches queue-system groups to FDMA extraction/injection, initializes RX/TX descriptor metadata, and allocates physical FDMA memory. Start registers NAPI using the chip operation table's poll callback, enables NAPI, activates RX, then activates TX.

The IRQ handler disables DB interrupts, acknowledges DB interrupts, schedules NAPI, and logs/clears FDMA errors. NAPI repeatedly checks completed RX descriptors, parses IFH to select a netdev, strips IFH/FCS, applies PTP timestamping and bridge offload marks, submits skbs, recycles descriptors, reloads FDMA, completes NAPI, and reenables interrupts. TX copies IFH and payload into the next done descriptor buffer and reloads the TX channel.

## Dependencies
- Linux networking, interrupt, DMA, skb, and NAPI APIs.
- Common FDMA descriptor API and register macros.
- Sparx5 IFH parsing, PTP RX timestamping, port forwarding urgency, internal-port helpers, and bridge-mask state.
- Shared constants `FDMA_XTR_CHANNEL`, `FDMA_INJ_CHANNEL`, `XTR_QUEUE`, `INJ_QUEUE`, `IFH_LEN`, and FDMA descriptor limits.

## Integration Points
- Common Sparx5 variants use this file directly; LAN969x reuses `sparx5_fdma_reload()`, `sparx5_fdma_injection_mode()`, `sparx5_fdma_start()`, and `sparx5_fdma_stop()` while supplying its own init/poll/xmit.
- Netdev transmit paths call the operation-table FDMA xmit callback.
- Receive delivery integrates with netdev stats, bridge offload marks, and PTP timestamping.
- FDMA start/stop is tied to device open/close or driver lifecycle.

## Risks
- RX datapointers use `virt_to_phys()` for skb data, so this common path assumes a memory/DMA model compatible with physical addressing rather than streaming DMA mapping.
- TX descriptor selection advances before checking descriptor completion; full-ring behavior returns `-EINVAL`.
- Allocation failure in TX after successful RX allocation does not free RX resources in `sparx5_fdma_init()`.
- `sparx5_fdma_stop()` ignores the result of the RX-empty poll.
- NAPI is added in `sparx5_fdma_start()`; repeated start/stop sequencing must not double-add NAPI.

## Test/Build Signals
- Build is part of the base `sparx5-switch.o`.
- Runtime tests should cover RX, TX, interrupt masking/unmasking, NAPI completion, ring reuse, inactive-source-port handling, bridge offload marks, and RXFCS trimming.
- FDMA error interrupt injection or fault tests should verify ratelimited logs and register clearing.
- Start/stop/open/close loops are important for catching NAPI and descriptor lifecycle issues.
