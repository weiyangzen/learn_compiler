# Research: sources/linux/drivers/net/ethernet/broadcom/bcm63xx_enet.h

## Purpose

`bcm63xx_enet.h` defines BCM63xx Ethernet driver constants, MIB register indices, software counter storage, and the shared private state structure used by both the standalone MAC and integrated-switch implementations in `bcm63xx_enet.c`.

## Important APIs and Data Structures

- Ring defaults and limits include `BCMENET_DEF_RX_DESC`, `BCMENET_DEF_TX_DESC`, DMA burst limits for MAC and switch, TX FIFO threshold, and `BCMENET_MAX_MTU`.
- `ETH_MIB_*` constants index the standalone MAC MIB counter registers for TX/RX octets, packet classes, errors, collisions, pause, and control frames.
- `ETHSW_MIB_*` constants index integrated switch MIB counters, including larger jumbo size buckets and switch-specific drops/QoS counters.
- `struct bcm_enet_mib_counters` stores accumulated or sampled 64-bit/32-bit MAC and switch statistics used by ethtool.
- `struct bcm_enet_priv` is the central private state used by both MAC and switch modes. It stores MMIO base, IRQs, DMA descriptor addresses and CPU views, NAPI state, RX/TX ring cursors and buffers, retry timer, locks, PHY/MII configuration, pause settings, MIB work/mutex, clocks, netdev/platform pointers, hardware MTU, mode flag, switch port data, DMA masks, SRAM flag, channel width, and descriptor shift.

## Control Flow

The header shapes the runtime allocation and control paths in `bcm63xx_enet.c`. Probe initializes `struct bcm_enet_priv` from platform data and mode defaults. MTU changes compute `hw_mtu`, RX DMA buffer size, and fragment size. Open uses ring sizes and DMA fields to allocate rings and program DMA registers; RX/TX helpers update the descriptor counts and cursor fields; stop frees the same resources. PHY callbacks and ethtool operations use the PHY, pause, and MIB fields. Switch open/polling uses `enet_is_sw`, `used_ports`, `num_ports`, `sw_port_link`, and `enetsw_mdio_lock`.

## Dependencies

The header includes Linux type, MII, mutex, PHY, and platform-device headers, plus BCM63xx-specific register, I/O, and IUDMA headers. It relies on switch-port definitions such as `struct bcm63xx_enetsw_port` and `ENETSW_MAX_PORT` coming from those platform headers.

## Integration Points

- `bcm63xx_enet.c` consumes this header for all private state and MIB definitions.
- BCM63xx platform data populates PHY, switch-port, DMA, and clock-dependent fields in `struct bcm_enet_priv`.
- Ettool stats tables rely on `struct bcm_enet_mib_counters` member names and widths.
- DMA code relies on ring-size, burst, descriptor-shift, and channel-width fields to support multiple BCM63xx IUDMA variants.
- Phylib and generic MII paths use the private PHY state fields and MDIO callbacks.

## Risks

- `struct bcm_enet_priv` is shared by MAC and switch modes; fields valid only in one mode must be initialized defensively.
- MIB field widths must match ethtool stats-table expectations; changing a member type affects offset/size based extraction.
- DMA descriptor shift/channel width fields are platform-sensitive and can corrupt descriptor programming if misconfigured.
- Ring-size fields are user-adjustable through ethtool, so allocation and cursor logic depends on them remaining sane.
- Switch port arrays depend on `ENETSW_MAX_PORT` and platform `num_ports` being consistent.

## Test and Build Signals

Build signals are successful compilation of `bcm63xx_enet.c` with all BCM63xx register and switch-port definitions available. Runtime validation is indirect through MAC and switch driver operation: correct default rings, MTU-derived buffer sizing, RX/TX DMA completion, ethtool stats extraction, PHY attach/link changes, pause settings, switch port polling, and clean allocation/free paths.
