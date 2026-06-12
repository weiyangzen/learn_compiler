# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac.h

## Purpose
This is the central private header for the STMMAC driver. It defines resources, queue state, descriptor bookkeeping, FPE, TC parser entries, PPS/RSS/flow steering state, EST configuration, MSI naming, the main `struct stmmac_priv`, driver state bits, and prototypes shared across STMMAC implementation files.

## Important APIs/Data Structures
- `struct stmmac_priv` is the main per-device state object, holding netdev/device pointers, hardware callbacks, DMA queue state, phylink, stats, capabilities, PTP/MMC/EST addresses, FPE state, TC entries, RSS, XDP, workqueue state, and platform data.
- `struct stmmac_tx_queue` and `struct stmmac_rx_queue` store descriptor rings, DMA addresses, buffer tracking, NAPI/XSK/page-pool state, and queue indices.
- `struct stmmac_resources` carries MMIO, IRQ, and MAC address resources from bus/platform code.
- `struct stmmac_est`, `stmmac_rss`, `stmmac_tc_entry`, `stmmac_flow_entry`, and `stmmac_rfs_entry` support TSN, RSS, and traffic-control offloads.
- Public internal prototypes cover probe/remove, MDIO, PCS, PTP, XDP, queue reinitialization, ethtool registration, suspend/resume, and TAS base-time calculation.

## Control Flow
This header has no executable control flow. It defines shared state consumed by probe, open/close, TX/RX datapaths, ethtool, PTP, FPE, EST, DMA, and hardware interface modules.

## Dependencies
- Includes clock, hrtimer, VLAN, phylink, PCI, PTP, timestamp, reset, page-pool, XDP, BPF, and shared STMMAC headers.
- Requires `common.h` for queue limits, descriptor sizes, stats, and capability constants.
- Many listed files include this header for access to `stmmac_priv` and queue structures.

## Integration Points
- `hwif.c` fills `priv->hw`, register base pointers, and callback tables.
- `stmmac_ethtool.c` reads queue sizes, RSS, PTP, MMC, FPE, stats, and capability fields from `stmmac_priv`.
- `dwxgmac2_dma.c`, `dwxgmac2_core.c`, EST, FPE, timestamp, ring mode, and PCI helpers rely on the structures declared here.

## Risks
- `struct stmmac_priv` is highly shared; field lifetime, locking, and cacheline placement matter for datapath correctness and performance.
- Queue arrays are sized by maximum constants while active counts come from platform/capability fields; callers must bound queue indices.
- Descriptor format flags (`extend_desc`, `chain_mode`, `descriptor_mode`) must remain consistent with selected descriptor and mode ops.
- PTP/MMC/EST address fields are derived offsets; bad hardware selection creates widespread invalid MMIO access.

## Test/Build Signals
- Nearly every STMMAC build includes this header, so structural mismatches surface at compile time.
- Runtime validation spans probe, link, TX/RX, XDP/XSK, PTP, ethtool stats, FPE, EST, RSS, queue reconfiguration, suspend/resume, and remove paths.
