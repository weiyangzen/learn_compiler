# Research: sources/linux/drivers/net/ethernet/amd/sunlance.c

## Purpose
`sunlance.c` is the SPARC/SBus LANCE Ethernet driver. It supports plain LANCE devices, LANCE behind `ledma`, and SBus cards with `lebuffer` PIO memory. The driver handles DMA-controller setup, PIO and DVMA descriptor access variants, carrier auto-selection between TPE/AUI, multicast filtering, platform probing, and netdev operation.

## Important APIs/Data Structures
Hardware state is described by `struct lance_init_block`, `struct lance_rx_desc`, and `struct lance_tx_desc`, containing the initialization block, rings, and fixed RX/TX buffers. `struct lance_private` stores LANCE register mappings, optional LEDMA register mappings, optional PIO init block, coherent DMA init block, ring indices, platform devices, cable selection flags, busmaster CSR value, function pointers for PIO vs DVMA ring/RX/TX paths, multicast retry timer, and backpointers.

Important functions include `load_csrs()`, `lance_init_ring_dvma()`, `lance_init_ring_pio()`, `init_restart_ledma()`, `init_restart_lance()`, `lance_rx_dvma()`, `lance_tx_dvma()`, `lance_rx_pio()`, `lance_tx_pio()`, `lance_interrupt()`, `lance_open()`, `lance_close()`, `lance_reset()`, `lance_start_xmit()`, `lance_set_multicast()`, `sparc_lance_probe_one()`, `sunlance_sbus_probe()`, and `sunlance_sbus_remove()`.

## Control Flow
The platform driver matches OF nodes named `le`. Probe determines whether the parent is `ledma`, `lebuffer`, or neither, then calls `sparc_lance_probe_one()`. That function allocates a netdev, maps LANCE registers, optionally maps LEDMA registers, chooses PIO-buffer or coherent-DMA init block storage, installs function pointers for the chosen access mode, reads OF properties for busmaster settings, burst sizes, and cable selection, resets LEDMA if present, sets netdev ops/ethtool ops/IRQ, initializes the multicast retry timer, registers the netdev, and stores driver data.

Open stops LANCE, requests a shared IRQ, programs LEDMA upper address bits if present, clears mode and multicast filters, initializes rings, loads CSR1/CSR2/CSR3, starts the queue, initializes/restarts LANCE, and, when auto-select is enabled, transmits a fake packet to provoke carrier detection. Transmit copies skb data into the current PIO or DVMA TX buffer, pads to minimum length, sets descriptor ownership, advances the TX producer, stops the queue when full, kicks transmit demand, optionally reads CSR for E-cache invalidation, and frees the skb.

Interrupt handling acknowledges CSR0 events, dispatches RX and TX through the selected function pointers, updates stats for babble/missed packets, and restarts the chip after memory errors. TX completion handles error counters, auto-switches cable on carrier loss when enabled, restarts after buffer/underflow errors, and wakes the queue when descriptors free. RX completion allocates skb storage, copies packet data from PIO or DVMA buffers, submits with `netif_rx()`, and returns descriptors to chip ownership. Multicast updates stop and restart the chip; if TX is active, a timer retries later.

## Dependencies
The file depends on SPARC/SBus-specific APIs: `sbus_read*()`, `sbus_write*()`, OF platform devices/resources, IDPROM MAC address, LEDMA register definitions, auxio link-test control, coherent DMA allocation, and platform driver infrastructure. It also uses generic netdevice, skbuff, CRC32 multicast hash, ethtool, timers, and spinlocks.

## Integration Points
The driver integrates as a `platform_driver` with OF match name `le`. It integrates with netdev through `sparc_lance_ops`, with ethtool through basic driver info/link ops, with platform remove through `platform_get_drvdata()`, and with OF parent devices to discover LEDMA or lebuffer mode. It also uses `idprom->id_ethaddr` for the MAC address and OF properties for burst and cable configuration.

## Risks
PIO and DVMA modes duplicate ring/RX/TX logic and must stay behaviorally aligned. LEDMA setup includes cache-drain, burst-size, FIFO invalidation, and cable-selection bits, all hardware-sensitive. Auto carrier selection restarts the device from TX completion context on carrier loss. Multicast updates can be called from contexts that cannot sleep, so the retry timer avoids busy TX state. The driver uses fixed-size internal buffers and copies packets rather than streaming skb DMA. Reset and error recovery must reload CSRs after STOP because STOP resets byte/control modes.

## Test/Build Signals
Build signals require SPARC/SBus platform headers and matching OF/platform infrastructure. Runtime signals include OF probe for `le`, successful register and buffer mapping, netdev registration with IDPROM MAC, `ip link set up` requesting IRQ and starting LANCE, RX/TX counters increasing, carrier auto-selection logs when applicable, multicast/promiscuous changes without stuck TX, TX timeout reset recovery, and clean platform remove freeing mapped/coherent resources.
