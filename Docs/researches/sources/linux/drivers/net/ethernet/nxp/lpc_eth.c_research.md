# Research: sources/linux/drivers/net/ethernet/nxp/lpc_eth.c

## Purpose
`lpc_eth.c` implements the NXP LPC Ethernet MAC driver as a platform driver matched by `nxp,lpc-eth`. It exposes a Linux `net_device`, manages LPC MAC registers, descriptor memory, MDIO/PHY attachment, NAPI receive/transmit completion, multicast filtering, ethtool basics, and suspend/resume handling.

## Important APIs/Data Structures
The main private state is `struct netdata_local`, which holds the `platform_device`, `net_device`, PHY node, MMIO base, clock, MDIO bus, NAPI instance, link state, spinlock, and a single coherent DMA area split into TX descriptors/status/buffers and RX descriptors/status/buffers. Hardware descriptors are `struct txrx_desc_t`; receive completion metadata uses `struct rx_status_t`.

The driver registers `lpc_netdev_ops` with `.ndo_open`, `.ndo_stop`, `.ndo_start_xmit`, `.ndo_set_rx_mode`, `.ndo_eth_ioctl`, `.ndo_set_mac_address`, and `.ndo_validate_addr`. `lpc_eth_ethtool_ops` provides driver info, message level accessors, link reporting, and PHY-backed link settings. MDIO is exported through `lpc_mdio_read`, `lpc_mdio_write`, and `lpc_mdio_reset`.

## Control Flow
Probe configures MII/RMII mode, allocates an Ethernet device, gets the clock, maps the MMIO resource, requests the IRQ, allocates or borrows DMA memory, reads or generates a MAC address, resets the MAC, initializes MDIO, registers the netdev, and enables wakeup support. Open enables the clock, resumes the PHY, resets and initializes the MAC, starts PHY state tracking, starts the netdev queue, and enables NAPI.

TX starts in `lpc_eth_hard_start_xmit`: the skb is copied into the next fixed-size DMA TX buffer, the descriptor is filled, the producer index is advanced, and the skb is freed. Completion is handled in `__lpc_handle_xmit` from NAPI, which walks hardware consume indexes, updates stats, and wakes the queue when ring pressure falls. RX runs in `__lpc_handle_recv`, which walks producer/consumer indexes, checks status bits, copies good packets into new skbs, submits them with `netif_receive_skb`, and advances the consume index. The IRQ handler clears and disables interrupts, then schedules NAPI; NAPI re-enables interrupts after completing the budget.

## Dependencies
The file depends on platform resources, device tree, LPC32xx SoC helpers, clocks, DMA coherent memory, PHYLIB, MDIO helpers, NAPI, netdev/ethtool APIs, and memory-mapped I/O helpers. It optionally uses internal IRAM when the `use-iram` device property is present and the LPC32xx IRAM helper can supply enough space.

## Integration Points
Device tree supplies the compatible string, optional `phy-mode`, optional `phy-handle`, optional child `mdio` bus, optional MAC address, and optional `use-iram`. The PHY integration flows through `of_mdiobus_register`, `phy_find_first` or `of_phy_find_device`, and `phy_connect`. Network-stack integration is through `register_netdev`, NAPI, ethtool, and `phy_do_ioctl_running`. Power management integrates with platform-driver suspend/resume and device wakeup.

## Risks
TX and RX both copy packet data instead of mapping skbs directly, which is simple but can limit throughput and makes buffer sizing important. The fixed frame buffer size is `ENET_MAXF_SIZE` and jumbo frames are not supported. `__lpc_eth_init` has a subtle expression `tmp &= ~LPC_COMMAND_RXENABLE | LPC_COMMAND_TXENABLE`, so operator precedence and intended bit clearing should be reviewed carefully before changing that path. Error handling around IRAM fallback depends on matching `use_iram_for_net` and `lpc32xx_return_iram` size checks. The RX path allocates a fresh skb for every received packet and drops on allocation failure.

## Test/Build Signals
Build coverage requires the platform driver, PHYLIB, MDIO, device tree, and LPC32xx platform support. Runtime signals include successful `register_netdev`, `lpc_mii_init`, PHY attachment logs, interrupts reaching NAPI, TX/RX stats movement, and ethtool link settings passing through PHYLIB. Suspend/resume should be tested with link up and link down, plus wakeup enabled and disabled, because the driver manipulates clocks, reset state, and IRQ wake.
