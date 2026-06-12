# Research: sources/linux/drivers/net/wireless/ath/ath11k/ce.h

## Purpose
`ce.h` declares Copy Engine constants, firmware-shared CE configuration layouts, host CE ring/pipe state, and the public CE APIs used by ath11k bus, core, HTC, and datapath code.

## Important APIs and data structures
- Direction constants `PIPEDIR_*` define host-relative service-to-pipe routing for QMI.
- `struct service_to_pipe` and `struct ce_pipe_config` are little-endian layouts shared with target firmware.
- `struct ce_attr` describes host ring sizes, max transfer size, flags, and send/receive callbacks.
- `struct ath11k_ce_ring` stores coherent descriptor memory, CE/host DMA addresses, software indices, HAL ring id, and per-entry SKB pointers.
- `struct ath11k_ce_pipe` groups source/destination/status rings, callbacks, tasklet, buffer sizing, and timestamp for one CE.
- `struct ath11k_ce` embeds the fixed maximum pipe array, shared CE lock, and shadow-register timers.
- Exported prototypes cover allocation, initialization, send, completion service, RX posting, cleanup, attribute lookup, byte swapping, and shadow config.

## Control flow
The header encodes the CE lifecycle expected by implementation users: allocate pipes, initialize SRNGs after firmware start, post receive buffers, send SKBs, service completions from IRQ/poll contexts, clean pipes during stop/recovery, and finally free coherent ring memory. `CE_RING_IDX_INCR()` expresses the power-of-two circular index movement used throughout the implementation.

## Dependencies
The header requires core kernel types such as `dma_addr_t`, `sk_buff`, spinlocks, and tasklets through included ath11k/kernel headers. It forward-declares `struct ath11k_base` but also defines structures embedded in `ath11k_base`, so `core.h` includes it.

## Integration points
Hardware parameter tables in `core.c` point to the external CE configuration arrays declared here. `ahb.c` inspects CE attributes to enable/disable CE interrupts. `core.c` and firmware/QMI setup pass CE pipe maps to target firmware. HTC and DP layers use callbacks configured in `ce.c` to consume completed messages.

## Risks
Several structures are firmware ABI or ring-memory contracts; field ordering, endian annotations, and alignment must not change casually. `CE_COUNT_MAX` bounds embedded storage, so new hardware with more engines requires coordinated changes. Power-of-two assumptions on ring entries are required by mask-based indexing, even though configuration comments state that requirement rather than enforcing it at the type level.

## Test/build signals
Any CE API or layout change should build all ath11k bus variants. Runtime validation is firmware startup, WMI/HTC connectivity, CE IRQ delivery, and stable operation through recovery and suspend/resume where CE shadow timers and disabled-interrupt pipes are active.
