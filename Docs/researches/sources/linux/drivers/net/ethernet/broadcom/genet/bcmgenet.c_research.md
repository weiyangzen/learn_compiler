# Research: sources/linux/drivers/net/ethernet/broadcom/genet/bcmgenet.c

## Purpose

`bcmgenet.c` is the main Linux netdev/platform driver for Broadcom GENET Ethernet controllers. It owns platform probing, net_device registration, ethtool operations, hardware parameter selection, DMA ring setup, transmit/receive datapaths, interrupt handling, multicast/filter programming, statistics, and system suspend/resume. The helper files `bcmmii.c` and `bcmgenet_wol.c` provide PHY/MDIO and Wake-on-LAN support invoked through the interfaces declared in `bcmgenet.h`.

## Important APIs/data structures

- `bcmgenet_probe()`, `bcmgenet_remove()`, `bcmgenet_shutdown()`, and `module_platform_driver()` bind the platform device to the netdev.
- `bcmgenet_netdev_ops` wires netdev callbacks including open, stop, transmit, timeout, set RX mode, set MAC address, stats, and carrier changes.
- `bcmgenet_ethtool_ops` wires driver info, stats, coalescing, pause, EEE, Wake-on-LAN, and RX flow classification operations.
- `struct bcmgenet_priv` from `bcmgenet.h` is the central device context. This file fills its register base, clock handles, IRQs, DMA rings, PHY state, WOL state, MIB counters, and hardware parameters.
- `struct bcmgenet_tx_ring`, `struct bcmgenet_rx_ring`, and `struct enet_cb` represent software ring state and per-descriptor skb/DMA mapping metadata.
- `struct bcmgenet_hw_params` and version-specific `bcmgenet_hw_params_v*` select register offsets, descriptor width, queue counts, HFB sizing, and hardware flags for GENET v1-v5 variants.
- Hardware access is abstracted through inline read/write helpers and ring accessors that account for version-specific register layouts and MIPS big-endian raw accesses.

## Control flow

- Probe allocates a multiqueue Ethernet device, obtains IRQs and MMIO resources, initializes locks/default pause/features, requests optional WOL IRQ, reads match data, enables clocks, selects hardware parameters, sets DMA masks, initializes MDIO support, configures queue counts/stats, disables the main clock, then registers the netdev.
- Open enables the main clock, powers internal PHY when needed, resets and initializes UniMAC, reapplies feature settings, programs the MAC address and HFB, initializes DMA rings, requests IRQ0/IRQ1, probes/connects the PHY, applies pause settings, starts NAPI/MAC/link monitoring, starts PHY, and starts TX queues.
- Transmit starts in `bcmgenet_xmit()`: choose ring from skb queue mapping, reserve descriptors, prepend a 64-byte transmit status block if needed, DMA-map skb head/frags, program descriptors, update ring producer state, stop the queue on low descriptors, and notify TDMA by writing `TDMA_PROD_INDEX`.
- TX completion is handled by IRQ1 scheduling TX NAPI, `bcmgenet_tx_poll()`, and `__bcmgenet_tx_reclaim()`, which reads TDMA consumer indexes, unmaps descriptors, consumes completed skbs, updates per-ring u64 stats, and wakes queues.
- RX completion is handled by IRQ1 scheduling RX NAPI, `bcmgenet_rx_poll()`, and `bcmgenet_desc_rx()`, which reads RDMA producer indexes, refills descriptors, parses the 64-byte receive status block, validates DMA flags/length, trims RSB/FCS, sets protocol/checksum state, updates stats, and submits packets through GRO.
- Close and non-WOL suspend paths stop TX queues, disable RX/TX and HFB, stop PHY as requested, tear down DMA, disable NAPI/interrupts, cancel IRQ work, reclaim TX, free DMA buffers, disconnect PHY, release IRQs, power down internal PHY, and disable clocks.
- Suspend/resume has a bifurcated WOL path. WOL suspend keeps selected RX filters and RX hardware active while disabling normal TX/NAPI/IRQ1. Resume either reuses a still-active WOL MAC datapath or reinitializes the full hardware state after reset.

## Dependencies

- Kernel networking core: `net_device`, NAPI, multiqueue TX/RX queues, skb APIs, GRO, ethtool, u64 stats, net DIM, and netdev feature flags.
- DMA API for mapping/unmapping skb data, coherent DMA mask setup, and descriptor physical addresses.
- Platform, OF, ACPI, clock, interrupt, and PM frameworks.
- PHY/libphy via exported helper routines in `bcmmii.c`.
- WOL programming via exported helper routines in `bcmgenet_wol.c`.
- Register definitions, descriptors, counters, hardware flags, and helper declarations from `bcmgenet.h` and `../unimac.h`.

## Integration points

- Device tree compatible strings `brcm,genet-v1` through `brcm,genet-v5`, `brcm,bcm2711-genet-v5`, and `brcm,bcm7712-genet-v5`, plus ACPI ID `BCM6E4E`, select platform data.
- The external `mdio-bcm-unimac` module is a soft dependency and receives a child platform device from the MII helper.
- `bcmgenet_mii_init()`, `bcmgenet_mii_probe()`, `bcmgenet_mii_config()`, `bcmgenet_phy_pause_set()`, `bcmgenet_phy_power_set()`, and `bcmgenet_mii_exit()` are cross-file PHY integration hooks.
- `bcmgenet_get_wol()`, `bcmgenet_set_wol()`, `bcmgenet_wol_power_down_cfg()`, and `bcmgenet_wol_power_up_cfg()` integrate ethtool WOL and PM.
- EtHTool RXNFC filters are translated into Hardware Filter Block rules that can also be reused as wake filters.
- PM hooks cooperate with netdev running state, PHY state machine, clock framework, and system wakeup accounting.

## Risks

- The TX path mutates skb headroom for hardware status blocks and has complex unwind logic for partial DMA map failure; descriptor pointer rollback and skb ownership are high-risk areas.
- RX assumes 64-byte RSB plus 2-byte alignment when pulling received data; incorrect hardware feature state or CRC forwarding can corrupt packet length handling.
- DMA teardown relies on timeout polling and fixed sleeps; hardware that fails to quiesce can leave descriptors or skbs in ambiguous states.
- Version-specific register offsets and feature flags are pervasive; adding a new variant can silently misprogram DMA/HFB/RBUF/TBUF if hardware parameters are incomplete.
- WOL suspend/resume has two state machines: the MAC may remain partially active or be reset. Resume must avoid double-freeing DMA/NAPI state while restoring filters and IRQs.
- Link/MDIO interrupts share IRQ0 with other status bits; missed masking/clearing can cause spurious work or lost PHY events.

## Test/build signals

- Build coverage should include `CONFIG_BCMGENET` with `mdio-bcm-unimac`, PHYLIB, PM sleep, OF, ACPI, 32-bit and 64-bit DMA configurations, and big-endian MIPS if applicable.
- Useful compile checks include warnings around `struct ethtool_keee`, `kzalloc_objs()`, `net_dim`, u64 stats helpers, and platform match data.
- Runtime smoke signals: probe/register succeeds, `ip link set up/down` repeatedly does not leak IRQs/skbs, PHY attaches, carrier changes are reported, TX/RX pass traffic, ethtool stats/coalescing/pause/EEE work, and RXNFC filters can be inserted/deleted.
- Stress signals: multiqueue traffic, fragmented SKBs, checksum offload on IPv4/IPv6/UDP/TCP, RX allocation failure injection, TX DMA map failure injection, suspend/resume with and without WOL, and internal/external PHY variants.
