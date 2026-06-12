# Research: sources/linux/drivers/net/ethernet/microchip/lan865x/lan865x.c

## Purpose
This file implements the Microchip LAN8650/1 10BASE-T1S MAC-PHY Ethernet SPI driver. It binds as an SPI driver, initializes the OA-TC6 transport, configures MAC address and errata-required receive alignment, exposes netdev operations, and manages multicast/promiscuous filtering.

## Important APIs/Data Structures
`struct lan865x_priv` holds the netdev, SPI device, OA-TC6 handle, and deferred multicast work. Netdev operations include open/close, transmit, RX mode update, MAC address change, address validation, and PHY ioctl. Register helpers write MAC address registers, hash registers, network control, network config, and TSU timer increment.

## Control Flow
Probe allocates an Ethernet device, initializes OA-TC6, applies TSU timer and zero-align receive frame configuration, obtains or randomizes the MAC address, programs the hardware MAC, assigns netdev operations and ethtool ops, then registers the netdev. Open enables TX/RX in `LAN865X_REG_MAC_NET_CTL`, starts PHY, and starts the queue. Close stops the queue and PHY before disabling TX/RX. TX is delegated to `oa_tc6_start_xmit`. RX mode changes schedule work that programs promiscuous, all-multicast, specific multicast hash, or local-address-only mode.

## Dependencies
The driver depends on SPI, netdevice, PHY, ethtool PHY helpers, and `linux/oa_tc6.h`. OA-TC6 provides register access, transport initialization, TX, teardown, and errata helper `oa_tc6_zero_align_receive_frame_enable`.

## Integration Points
It registers with SPI IDs `lan8650` and `lan8651` plus matching OF compatibles. PHY integration uses `phy_start`, `phy_stop`, PHY ethtool ksettings, and `phy_do_ioctl_running`. The network stack calls the netdev ops for packet TX, MAC changes, and multicast list updates.

## Risks
Multicast programming is asynchronous, so removal must cancel work before freeing state. MAC address programming has a partial-write rollback path that can itself fail. The hash filter is probabilistic and may admit extra multicast traffic. Hardware configuration follows AN1760 and errata guidance for Rev.B0/B1; other revisions may require different settings.

## Test/Build Signals
Build requires `CONFIG_LAN865X` and OA-TC6 availability. Runtime signals include SPI probe success, netdev registration, successful open/close, PHY link management, TX through OA-TC6, multicast filter register writes without errors, and no probe failures from TSU or zero-align configuration.
