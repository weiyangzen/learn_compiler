# Research: sources/linux/drivers/net/can/esd/esdacc.c

## Purpose
Shared ESDACC controller implementation used by the esd 402 PCI wrapper. It handles reset/open/close, TX FIFO writes, bit timing, error counters, controller restart, hardware timestamp conversion, DMA bus-master message decoding, CAN skb creation, state changes, and card-level interrupt dispatch.

## Important APIs/data structures
Exported-to-module functions include `acc_init_ov()`, `acc_init_bm_ptr()`, `acc_open()`, `acc_close()`, `acc_start_xmit()`, `acc_get_berr_counter()`, `acc_set_mode()`, `acc_set_bittiming()`, and `acc_card_interrupt()`. The file uses `struct acc_ov`, `struct acc_core`, `struct acc_net_priv`, and the `union acc_bmmsg` message types from `esdacc.h`.

## Control flow
Initialization reads overview version/features/core and timestamp frequencies, enables the new prescaler when supported, and lays out DMA FIFO pointers for overview and core message queues. Open enters a known stopped state if needed, calls `open_candev()`, enables RX/TX and error interrupts according to ctrlmode, leaves reset, syncs TX FIFO indexes, and starts the queue. TX checks FIFO occupancy, stops the queue near full, formats ID/DLC/RTR/one-shot bits, stores an echo skb, advances the software head, and writes data/DLC/ID in hardware-required order. Interrupt handling compares DMA-updated irq counters, masks pending sources, processes per-core bus-master messages, acknowledges counters, and unmasks all sources.

## Dependencies
It depends on bitfield, delay, I/O, ktime, SocketCAN device/skb/error helpers, and register/message definitions from `esdacc.h`.

## Integration points
`esd_402_pci-core.c` provides mapped registers, coherent DMA memory, netdevice allocation, and the top-level IRQ. SocketCAN state helpers handle bus-off recovery and error state stats. Hardware timestamp values are attached to RX and echoed TX skbs.

## Risks
The bus-master FIFO ABI is fixed at 256 messages of 32 bytes; tail/head handling must stay modulo 256. TX FIFO head/tail software state is updated from both xmit and interrupt paths without a local lock, relying on netdev queue serialization and IRQ behavior. Restart from bus-off intentionally delays `netif_wake_queue()` until an error-active message arrives. Timestamp conversion assumes 80 MHz, enforced by the PCI wrapper.

## Test/build signals
Runtime signals include state transition/error frames, bus-off handling, TX abort/drop stats, RX overrun error frames, hardware timestamps on RX/TX echo, warnings for TX FIFO mismatch, and `IRQ_NONE` when DMA irq counters do not change.
