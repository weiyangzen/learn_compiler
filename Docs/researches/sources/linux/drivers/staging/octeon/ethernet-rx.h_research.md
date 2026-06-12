# Research: sources/linux/drivers/staging/octeon/ethernet-rx.h

## Purpose
Declares RX lifecycle hooks and provides the packet-buffer pool refill helper for the Octeon Ethernet driver.

## Important APIs/Data Structures
Declares `cvm_oct_poll_controller()`, `cvm_oct_rx_initialize()`, and `cvm_oct_rx_shutdown()`. Inline `cvm_oct_rx_refill_pool()` reads `FAU_NUM_PACKET_BUFFERS_TO_FREE`, refills the packet FPA pool, and restores the counter for allocation shortfall.

## Control Flow
Callers invoke initialization/removal hooks from driver probe/remove. RX paths and the periodic refill worker call the inline refill helper with a threshold to decide whether to allocate packet buffers.

## Dependencies
Depends on FAU counters from `ethernet-defines.h`, FPA pool constants, and `cvm_oct_mem_fill_fpa()` from `ethernet-mem.c`.

## Integration Points
Included by `ethernet.c` and `ethernet-rx.c`; refill integrates RX packet consumption with hardware pool replenishment.

## Risks
Counter accounting must match RX zero-copy/free paths. If allocation only partially succeeds, the helper re-adds the deficit; incorrect counts can starve or overfill the FPA pool.

## Test/Build Signals
Under RX load, packet-buffer refills should occur without repeated pool-starvation warnings; shutdown should call `cvm_oct_rx_shutdown()` after polling stops.
