# Research: sources/linux/drivers/net/ethernet/seeq/sgiseeq.c

## Purpose
- Implements the SGI Seeq8003 Ethernet driver using SGI HPC3 DMA descriptors and Seeq registers.
- Handles platform probing, DMA ring allocation, RX/TX ring setup, chip/HPC reset, packet receive/transmit, interrupt handling, multicast mode, timeout reset, and platform-driver registration.

## Important APIs/Data Structures
- `struct sgiseeq_private` stores DMA ring memory, cached uncached descriptor pointers, HPC/SEEQ register pointers, RX/TX producer/consumer indices, EDLC mode/control bits, receive mode, and TX lock.
- `struct sgiseeq_init_block` contains aligned RX and TX descriptor arrays; each descriptor embeds an `hpc_dma_desc`, padding to 128 bytes, and an skb pointer.
- `sgiseeq_probe()` allocates the netdev and non-coherent descriptor block, initializes rings, assigns platform MAC/HPC resources, configures HPC timing, detects EDLC behavior, registers the netdev, and stores platform data.
- `sgiseeq_open()` requests IRQ, calls `init_seeq()`, and starts the queue; `sgiseeq_close()` stops queue, resets hardware, frees IRQ, and purges rings.
- `sgiseeq_rx()` consumes completed RX descriptors, handles copybreak vs full skb replacement, records errors, remaps buffers, advances ring EOR markers, and restarts RX if needed.
- `sgiseeq_start_xmit()` maps skb data, fills a TX descriptor, appends it to the HPC DMA chain safely, kicks DMA if idle, and stops the queue when no slots remain.

## Control Flow
- Module platform-driver registration matches platform devices named `sgiseeq`.
- Probe obtains `struct sgiseeq_platform_data`, uses its HPC registers, IRQ, and MAC address, allocates DMA-visible rings, sets descriptor `pnext` links, configures HPC PIO/DMA timing, resets the chip, detects EDLC, and registers the netdev.
- Open resets HPC/SEEQ, initializes rings and Seeq interrupt/status registers, points HPC RX/TX next-descriptor registers at the ring, enables RX, and starts queueing.
- The IRQ handler clears the HPC IRQ, always services RX, services TX if outstanding descriptors exist, wakes the queue if space is available, and serializes through `tx_lock`.
- Timeout and multicast-mode changes reset/reinitialize the device to recover state or reprogram receiver mode.
- Remove unregisters the netdev, frees the non-coherent descriptor block, and frees the netdev.

## Dependencies
- Uses SGI-specific headers and data structures: `asm/sgi/hpc3.h`, `asm/sgi/ip22.h`, `asm/sgi/seeq.h`, HPC3 Ethernet registers, and `sgiseeq_platform_data`.
- Uses Linux DMA mapping/sync APIs, platform driver APIs, netdev/skb APIs, IRQ handling, spinlocks, and etherdevice helpers.
- Depends on `sgiseeq.h` for Seeq register layout and status/command/control bit definitions.

## Integration Points
- Built when `CONFIG_SGISEEQ` selects `sgiseeq.o`.
- Platform data supplies the SGI HPC register block, MAC address, and IRQ; this driver does not parse device tree.
- Exposes standard netdev operations and uses legacy `netif_rx()` delivery rather than NAPI.
- DMA ring synchronization bridges CPU-visible descriptor updates and HPC DMA visibility.

## Risks
- Non-coherent DMA descriptor handling is delicate; missing `dma_sync_desc_cpu()`/`dma_sync_desc_dev()` calls can cause stale descriptor state.
- TX chain append ordering is race-sensitive because the HPC DMA engine may be walking the chain while software appends a descriptor.
- RX skb remapping does not explicitly check `dma_map_single()` failure in the receive refill path.
- `sgiseeq_probe()` contains duplicate HPC timing setup assignments, which is harmless but suggests maintenance risk.
- Multicast mode changes reset the device, which can disrupt in-flight packets.

## Test/Build Signals
- Successful probe prints the netdev name, `SGI Seeq8003`, and MAC address.
- Failure signals include page/DMA allocation failure, register-netdev failure, and IRQ request failure.
- Runtime validation includes RX/TX stats increasing, queue wake/stop behavior, timeout reset recovery, no descriptor ring stalls, and correct multicast/promiscuous receive mode after reset.
