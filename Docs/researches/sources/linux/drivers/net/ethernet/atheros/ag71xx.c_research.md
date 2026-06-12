# Research: sources/linux/drivers/net/ethernet/atheros/ag71xx.c

## Purpose
This file implements the Atheros AR71xx/AR9xxx/QCA built-in Ethernet MAC platform driver. It manages MMIO registers, MDIO, phylink integration, DMA descriptor rings, NAPI RX/TX polling, interrupt handling, ethtool stats/selftests, SoC variants, and OF platform binding.

## Important APIs/Data Structures
- `struct ag71xx` is the private state for rings, netdev, NAPI, MMIO base, phylink, resets, timers, and SoC config.
- `struct ag71xx_ring`, `struct ag71xx_desc`, and `struct ag71xx_buf` model TX/RX DMA rings.
- `struct ag71xx_dcfg` captures SoC-specific max frame length, FIFO values, descriptor length mask, type, and TX hang workaround.
- `ag71xx_netdev_ops`, `ag71xx_ethtool_ops`, and `ag71xx_phylink_mac_ops` expose netdev, ethtool, and phylink behavior.
- `ag71xx_mdio_probe()` creates the MDIO bus used by child PHYs.

## Control Flow
Probe validates OF data, allocates the netdev, maps MMIO, obtains clocks/resets, requests IRQ, initializes NAPI/timers/work, chooses ring sizing and RX alignment rules, gets MAC address and PHY mode, resets hardware, registers MDIO, creates phylink, and registers the netdev. Open connects phylink to the OF PHY, programs MTU and MAC address, allocates rings, enables NAPI and DMA descriptors, and starts phylink. TX maps an skb, fills one or more DMA descriptors, handles AR7100 split descriptors, advances producer index, and starts the TX engine. IRQ disables poll interrupts and schedules NAPI. NAPI reclaims TX, receives RX into skb lists, refills RX descriptors, handles overflow, and re-enables interrupts when complete. Stop reverses phylink and hardware/ring state.

## Dependencies
The driver depends on platform/OF APIs, phylink, OF MDIO, reset controls, clocks, MMIO accessors, DMA mapping, NAPI, net selftests, and Linux netdevice/ethtool APIs.

## Integration Points
OF compatibles select `ag71xx_dcfg` entries for AR7100, AR7240/7241/7242, AR9130, AR9330, AR9340, QCA9530, QCA9550, and QCA9560. Phylink mediates link configuration, pause, and PHY attachment. Ettool exposes hardware statistics and net selftests. The platform IRQ and reset/clock resources come from device tree.

## Risks
DMA ring correctness relies on descriptor ownership bits, memory barriers, and exact ring index accounting. Some SoCs require TX hang workarounds and fast resets on link reconfiguration. The MDIO bus pointer is declared `static` inside probe, which is unusual for per-device state. Error recovery schedules delayed restart work and must coordinate with phylink and NAPI. RX allocation failure relies on an OOM timer to reschedule polling.

## Test/Build Signals
Build requires `CONFIG_AG71XX` with PHYLINK and OF support. Runtime signals include successful OF probe, MDIO child registration, phylink attach/start, NAPI RX/TX traffic, ethtool statistics, selftest availability, MTU changes within SoC limits, and recovery after TX timeout or RX overflow.
