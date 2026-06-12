# Research: sources/linux/drivers/net/ethernet/socionext/netsec.c

## Purpose
This file implements the Socionext SynQuacer NETSEC Ethernet platform driver. It manages MMIO register access, firmware/microcode loading, GMAC/MDIO control, descriptor rings, page-pool RX buffers, NAPI, TX/RX interrupts, checksum and GSO offloads, XDP pass/drop/redirect/TX, ethtool coalescing, OF/ACPI probing, runtime PM, and netdev registration.

## Important APIs/Data Structures
- `struct netsec_priv` is the per-device state: TX/RX descriptor rings, ethtool coalescing, optional XDP program, register lock, NAPI, PHY interface and PHY/MDIO objects, MMIO and EEPROM mappings, device/netdev pointers, clock, message level, PHY clock frequency/address, and RX checksum feature state.
- `struct netsec_desc_ring` tracks coherent hardware descriptors, software descriptors, head/tail indices, pending XDP xmit count, page pool, XDP RX queue info, and TX-ring lock.
- `struct netsec_desc` tracks skb or XDP frame ownership, DMA address, CPU address, length, and buffer type.
- `struct netsec_de` is the hardware descriptor layout with attribute, upper/lower data-buffer address, and buffer-length fields.
- Netdev operations include init/uninit, open/stop, start_xmit, feature setting, MAC validation/address setting, PHY ioctl, `ndo_xdp_xmit`, and `ndo_bpf`.

## Control Flow
Probe obtains MMIO, EEPROM, and IRQ resources, allocates an Ethernet device, maps the register windows, reads the MAC address from firmware properties or EEPROM, parses OF or ACPI PHY information, validates the PHY reference clock, initializes coalescing defaults and MTU limit, enables runtime PM, checks the hardware revision, adds NAPI, sets netdev/ethtool/offload/XDP features, registers the MDIO bus, configures a 40-bit DMA mask if possible, and registers the netdev.

`ndo_init` allocates coherent TX/RX descriptor rings, powers down the PHY temporarily, resets hardware with microcode loading, restores PHY power, and initializes ring locks. Open prepares TX descriptors, creates and fills the RX page pool/descriptors, requests IRQ, connects the PHY via OF or ACPI path, starts the PHY and GMAC, enables NAPI and queueing, and unmasks TX/RX top-level interrupts.

The IRQ handler acknowledges TX/RX status, masks TX/RX interrupts under `reglock`, and schedules NAPI. NAPI cleans completed TX descriptors, processes RX descriptors up to budget, runs any attached XDP program, hands passing packets to GRO skbs, recycles or replaces page-pool buffers, flushes XDP redirects/TX doorbells, and re-enables interrupts when polling completes.

TX maps the skb head, prepares checksum/GSO control fields, writes one hardware descriptor, advances the ring, and rings the TX packet-count doorbell. XDP TX either reuses page-pool DMA mappings for in-driver `XDP_TX` or maps frames passed through `ndo_xdp_xmit`. Stop disables queue/NAPI/interrupts, stops GMAC, frees IRQ, uninitializes TX/RX packet rings, disconnects PHY, resets hardware without reloading microcode, and releases runtime PM.

## Dependencies
- Linux platform driver, netdevice, NAPI, PHYLIB/MDIO, ethtool, OF/ACPI property APIs, runtime PM, clocks, DMA coherent/mapping APIs, page_pool, XDP/BPF, GRO, checksum/GSO helpers, and MMIO accessors.
- Kconfig selects `PHYLIB`, `PAGE_POOL`, and `MII`; the driver is built by `CONFIG_SNI_NETSEC`.
- Hardware microcode is described through EEPROM-mapped address/size fields for HM, MH, and packet microengines.

## Integration Points
- Binds to OF compatible `socionext,synquacer-netsec` and ACPI ID `SCX0001` as platform driver `netsec`.
- Registers an MDIO bus named `SNI NETSEC MDIO`; OF uses `phy-handle`, while ACPI manually creates/registers a PHY at `phy-channel`.
- Integrates with PHYLIB link adjustment to start/stop and configure GMAC based on speed, duplex, RGMII mode, and flow-control/coalescing settings.
- Exposes ethtool driver info, link settings, link state, coalescing get/set, and message level.
- Advertises hardware features `NETIF_F_HIGHDMA`, RX checksum, GSO, IPv4/IPv6 checksum offload, and XDP actions basic/redirect/NDO xmit.

## Risks
- Several hardware waits spin until registers change, including reset, DMA stop, microengine startup, and mode transition. Missing timeouts in some loops can hang if hardware or firmware is broken.
- RX page-pool ownership is subtle when XDP is enabled: buffers may be passed to XDP_TX, redirected, recycled into skbs, or replaced with newly allocated pages.
- TX ring accounting shares a single queue across skb and XDP paths; lock usage and descriptor free-space checks must remain consistent to avoid queue stalls or descriptor overwrite.
- Microcode loading trusts EEPROM-provided physical addresses and sizes and maps them directly for register writes.
- OF and ACPI PHY discovery differ substantially, so changes in one path can leave the other untested.

## Test/Build Signals
- Build signals include `CONFIG_SNI_NETSEC`, OF, ACPI, PAGE_POOL, XDP/BPF, PM, and PHYLIB configurations.
- Probe success signals include valid MMIO/EEPROM mappings, MAC address selection, parsed PHY reference clock, supported F_TAIKI hardware revision, registered MDIO bus, and registered netdev.
- Interface-up validation should cover `ndo_init`, microcode load, hardware reset, RX page-pool fill, IRQ scheduling, NAPI RX/TX processing, PHY link transitions, checksum/GSO TX, RX checksum feature toggling, and ethtool coalescing writes.
- XDP validation should separately exercise XDP_PASS, XDP_DROP, XDP_TX, XDP_REDIRECT, and `ndo_xdp_xmit`, including rejection of XDP when MTU exceeds 1500.
