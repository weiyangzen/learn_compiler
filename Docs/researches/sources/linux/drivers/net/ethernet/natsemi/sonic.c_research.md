# Research: sources/linux/drivers/net/ethernet/natsemi/sonic.c

## Purpose
`sonic.c` is the shared National Semiconductor SONIC Ethernet controller core used by machine-specific drivers that include it after defining `SONIC_READ()` and `SONIC_WRITE()`. It implements descriptor allocation, open/close, controller initialization, TX submission, interrupt handling, RX delivery, multicast CAM programming, statistics, and TX timeout recovery.

## Important APIs/Data Structures
The core operates on `struct sonic_local` from `sonic.h`, including coherent descriptor subareas for CAM, TX descriptors, RX descriptors, and RX resources. Key internal APIs are `sonic_alloc_descriptors()`, `sonic_open()`, `sonic_close()`, `sonic_send_packet()`, `sonic_interrupt()`, `sonic_rx()`, `sonic_multicast_list()`, `sonic_get_stats()`, `sonic_init()`, and `sonic_tx_timeout()`. Descriptor helpers such as `sonic_tda_put()`, `sonic_rda_get()`, and `sonic_rra_put()` are provided by `sonic.h`.

## Control Flow
The machine driver first allocates and configures a netdev, sets DMA bit mode/register addressing, and calls `sonic_alloc_descriptors()`. On open, the core allocates RX SKBs, maps them for DMA, calls `sonic_init()`, and starts the queue. `sonic_init()` resets the chip, programs the receive resource area, RX descriptor ring, TX descriptor ring, CAM entry 0, CAM enable state, interrupt mask, RX/TX control defaults, and enables RX.

Transmit maps the SKB, appends a TX descriptor after the current EOL descriptor, clears the previous EOL bit, kicks TX, stores SKB/DMA bookkeeping, and stops the queue if the next descriptor is still occupied. The interrupt handler acknowledges status, drains RX packets, reaps TX descriptors, updates error/stat counters, retries selected TX errors, and disables interrupts on bus retry. RX processing replaces each consumed buffer if possible, passes the old SKB to the stack, updates the receive resource area, and advances descriptor EOL markers.

## Dependencies
This file depends on machine-specific inclusion context for register I/O and device IRQ setup. It uses Linux netdev, DMA mapping, SKB allocation, spinlocks, interrupt return types, and `sonic.h` constants/inlines. It assumes the descriptor block is DMA coherent, page-aligned enough not to cross a 64K boundary, and sized according to 16-bit or 32-bit SONIC bus mode.

## Integration Points
Machine drivers (`macsonic.c`, `xtsonic.c`, and similar platform ports) expose the core through their `net_device_ops`, request IRQs around `sonic_interrupt()`, and free the descriptor block on remove. The core integrates with netdev queue control, `netif_rx()`, `eth_type_trans()`, multicast address iteration, and standard `net_device_stats`.

## Risks
The core is textually included rather than linked as a normal shared object, so compile-time context and macro definitions are critical. TX and interrupt paths share descriptor state and rely on `lp->lock`; macsonic can route the same device through two IRQs, so interrupt reentrancy handling matters. RX buffer replacement failure intentionally reuses the old buffer and increments drops. Descriptor address arithmetic is 16-bit register oriented, so DMA address placement and 64K boundary assumptions are important.

## Test/Build Signals
Build signals come from successful compilation through each including platform driver. Runtime signals include successful RX SKB allocation/mapping at open, controller initialization completing without `sonic_quiesce()` warnings, packet TX/RX stats increasing, multicast CAM reloads under filter changes, TX timeout recovery restarting the adapter, and clean close unmapping all RX/TX DMA buffers.
