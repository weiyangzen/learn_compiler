# Research: sources/linux/drivers/net/ethernet/amd/sun3lance.c

## Purpose
`sun3lance.c` is an onboard AMD LANCE Ethernet driver for Sun3/Sun3x systems. It uses fixed platform assumptions for the onboard LANCE address and IRQ, allocates DVMA-visible shared memory for descriptors and packet buffers, and implements a small netdev driver for early Sun hardware.

## Important APIs/Data Structures
Hardware layout is described by `struct lance_memory`, which contains `struct lance_init_block`, TX/RX descriptor rings, and fixed packet buffers. Descriptor formats are `struct lance_rx_head` and `struct lance_tx_head`. Driver state is `struct lance_private`, holding I/O register base, DVMA memory pointer, RX/TX producer and consumer indices, and simple bit-based lock/queue-full flags.

Kernel-facing functions include `sun3lance_probe()`, `lance_probe()`, `lance_open()`, `lance_close()`, `lance_start_xmit()`, `lance_interrupt()`, `lance_rx()`, `set_multicast_list()`, module init, and module exit. The driver exposes `lance_netdev_ops`.

## Control Flow
Module init calls `sun3lance_probe()`, which rejects non-Sun3/Sun3x machines, checks known machine types, allows only one device, allocates an Ethernet netdev, calls `lance_probe()`, and registers the netdev. Probe maps or uses the onboard I/O address, verifies the CSR behavior looks like LANCE, allocates aligned DVMA memory, requests the fixed IRQ, copies the IDPROM MAC address, initializes the LANCE init block with byte-swapped MAC and ring pointers, sets netdev ops, and marks the link state present.

Open stops the chip, initializes rings, points CSR1/CSR2 at the init block, sets CSR3 byte-swap mode, starts initialization, waits for IDON or error, then enables interrupts and starts the netdev queue. Transmit stops the queue, uses a simple bit lock, copies skb data into the fixed TX buffer, pads to Ethernet minimum size, sets descriptor ownership last, advances the TX index, kicks transmit demand, frees the skb, and restarts the queue if the next descriptor is available.

Interrupt handling flushes cache, reads CSR0, acknowledges TX/RX/init interrupts and errors, walks TX completions, updates stats, restarts the device on FIFO/memory errors, wakes the queue when possible, and calls `lance_rx()` for receive interrupts. RX processing walks host-owned descriptors, validates SOP/EOP and error flags, allocates skbs, copies packet bytes from DVMA memory, submits them with `netif_rx()`, updates stats, and returns descriptors to chip ownership. Close stops the queue and chip.

## Dependencies
This file depends on Sun3/Sun3x architecture headers, IDPROM MAC data, DVMA allocation helpers, fixed IRQ definitions, low-level I/O access, cache flushing, and generic netdevice/skbuff APIs. It does not use PCI, platform devices, NAPI, or DMA mapping APIs.

## Integration Points
The integration point is module init/exit rather than a discoverable platform bus. Netdev integration is through `register_netdev()`, fixed `net_device_ops`, `netif_rx()`, and legacy interrupt-driven operation. The MAC address comes from `idprom->id_ethaddr`. Multicast integration is minimal and either enables promiscuous mode or broad multicast filtering rather than precise filtering.

## Risks
The driver is intentionally platform-specific and contains comments noting empirical address/IRQ assumptions. It uses a custom bit lock and local IRQ masking around TX descriptor publication rather than modern spinlock patterns. DVMA memory is allocated once and fixed-size; RX allocation failure can drop packets and must still return descriptors. Cache coherency relies on explicit `flush_cache_all()` in the interrupt path. Module cleanup unregisters and frees the netdev but does not mirror all probe resource cleanup visibly in the same detail, so resource lifetime assumptions are architecture-sensitive.

## Test/Build Signals
Build signals require Sun3/Sun3x architecture support and the relevant architecture headers. Runtime signals include successful probe on machine types 3/50, 3/60, or 3/80, IRQ allocation, printed MAC address, netdev registration, successful BOOTP/RARP or NFS-root traffic, TX/RX stats increasing, and no repeated CSR0 memory/FIFO error restarts.
