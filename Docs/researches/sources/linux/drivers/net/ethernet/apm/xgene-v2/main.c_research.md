# Research: sources/linux/drivers/net/ethernet/apm/xgene-v2/main.c

## Purpose
- This file is the main platform and netdev implementation for the APM X-Gene Ethernet v2 driver.
- It owns resource discovery, descriptor allocation, DMA buffer management, TX/RX datapath, NAPI/IRQ handling, netdev operations, timeout recovery, MDIO attachment, and platform probe/remove/shutdown.

## Important APIs/Data Structures
- Netdev callbacks are collected in `xgene_ndev_ops`: open, stop, start_xmit, set_mac_address, tx_timeout, and get_stats64.
- Platform registration is through `xge_driver` with ACPI ID `APMC0D80` and driver name `xgene-enet-v2`.
- Important internal helpers include `xge_get_resources()`, `xge_refill_buffers()`, `xge_create_desc_rings()`, `xge_open()`, `xge_close()`, `xge_napi()`, `xge_timeout()`, and `xge_probe()`.

## Control Flow
- Probe allocates an Ethernet netdev, stores `xge_pdata`, maps MMIO, gets MAC address/PHY mode/IRQ, installs ethtool ops, sets DMA mask, initializes hardware, configures MDIO/PHY, adds NAPI, and registers the netdev.
- Open creates TX/RX descriptor rings, refills RX buffers, enables NAPI and IRQs, starts RX DMA, starts the PHY, enables the MAC, and starts the TX queue.
- Transmit checks a descriptor slot, allocates a coherent packet buffer, copies SKB data into it, writes DMA address/length into the descriptor, kicks TX DMA, and advances the tail.
- IRQ disables DMA interrupts and schedules NAPI; NAPI polls TX completions and RX packets, replenishes RX buffers, completes when under budget, and re-enables interrupts.
- Timeout recovery stops queue/NAPI/interrupts, drains completions, frees pending SKBs, clears TX status, reinitializes TX descriptors and MAC, then restarts the queue.

## Dependencies
- Depends on `main.h` and all sibling v2 modules: CSR helpers, MAC helpers, ring helpers, MDIO config, and ethtool ops.
- Uses Linux platform device, netdev, DMA mapping/coherent allocation, NAPI, PHYLIB, IRQ, and ACPI matching APIs.

## Integration Points
- Integrates the v2 driver into the kernel as a platform driver and into networking as a registered Ethernet netdev.
- Connects resource discovery to hardware setup in `enet.c`, descriptor programming in `ring.c`, MAC state in `mac.c`, PHY management in `mdio.c`, and stats exposure in `ethtool.c`.
- The software `xge_stats` fields updated here are consumed by `get_stats64` and ethtool stats.

## Risks
- The file contains a duplicate `dma_addr_t dma_addr;` declaration in `xge_txc_poll()`, which is a direct compile-risk in the listed source.
- The allocation helpers `kzalloc_obj()` and `kzalloc_objs()` are used but not defined in the listed files; their availability must come from the wider kernel tree or this build will fail.
- TX allocates and copies into coherent buffers per packet, which is simple but expensive; failure handling drops SKBs without incrementing a TX error counter.
- `xge_napi()` calls `xge_intr_enable()` twice when completing, which is likely harmless but suspicious.
- RX refill occurs after each packet; refill failure can reduce ring availability and must be covered under memory pressure testing.

## Test/Build Signals
- Build signals are successful compilation/linking of `xgene-enet-v2.o` and resolution of all sibling helper symbols.
- Runtime signals include probe on ACPI `APMC0D80`, `register_netdev()` success, interrupt/NAPI traffic progress, `get_stats64` counter growth, and timeout recovery without leaks.
