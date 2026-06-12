# Research: sources/linux/drivers/net/ethernet/cortina/gemini.c

## Purpose
This file implements the Cortina/StorLink Gemini GMAC Ethernet platform driver. It handles global TOE/free-queue setup, per-port netdev registration, PHY integration, DMA descriptor rings, TX/RX/NAPI, IRQ handling, ethtool operations, statistics, MTU/features, and module init/exit.

## Important APIs/Data Structures
- Main state: `struct gemini_ethernet`, `struct gemini_ethernet_port`, `struct gmac_txq`, and `struct gmac_queue_page`.
- Netdev operations: `gmac_init()`, `gmac_open()`, `gmac_stop()`, `gmac_start_xmit()`, `gmac_set_rx_mode()`, `gmac_change_mtu()`, `gmac_set_features()`, and stats/MAC handlers.
- RX/TX ring functions: `gmac_setup_txqs()`, `gmac_clean_txq()`, `gmac_setup_rxq()`, `geth_setup_freeq()`, `geth_fill_freeq()`, `gmac_rx()`, and `gmac_napi_poll()`.
- Platform driver functions: `gemini_ethernet_probe()`, `gemini_ethernet_port_probe()`, remove callbacks, and module init/exit.

## Control Flow
The global platform probe maps registers, initializes locks/default queue sizing, and registers a child port driver. Each port probe allocates a netdev, maps per-port resources, attaches clock/reset/IRQ/PHY information, initializes ops/features, and registers the netdev. Opening a port resizes the shared free queue if needed, allocates per-port RX/TX queues, starts PHY/NAPI/DMA, and enables interrupts. RX IRQ disables RX interrupts and schedules NAPI; NAPI drains default RX queue descriptors into GRO frag SKBs, refills the shared free queue, and re-enables RX interrupts. TX maps SKB fragments into descriptors, updates hardware write pointer, cleans completed descriptors, and uses TX queue IRQs to wake stopped queues. Stop reverses IRQ, DMA, NAPI, PHY, and ring resources.

## Dependencies
Depends on platform device, OF/MDIO/PHY, reset/clock, coherent DMA, MMIO, NAPI/GRO/SKB, ethtool, CRC32 multicast hash, VLAN, TCP/IP header helpers, hrtimer, and register/descriptor definitions in `gemini.h`.

## Integration Points
Integrates with Linux netdev core via `net_device_ops`, ethtool via `ethtool_ops`, phylib through `of_phy_get_and_connect()`, device tree through two compatible strings (`cortina,gemini-ethernet` and `cortina,gemini-ethernet-port`), and Kbuild via `CONFIG_GEMINI_ETHERNET`.

## Risks
The shared free queue is used by both ports and requires careful locking and resize restrictions when the other port is running. DMA descriptor alignment is hardware-specific. Page reference accounting in RX/freeq paths is delicate. TX checksum/TSO behavior has hardware limitations for large non-TCP frames and includes software fallback.

## Test/Build Signals
Kconfig requires OF/HAS_IOMEM and selects PHYLIB/CRC32. Runtime signals include successful platform probe logs, PHY link changes, NAPI RX progress, ethtool stats, TX timeout dumps, queue alignment warnings, and interrupt/freeq refill behavior.
