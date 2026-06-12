# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_prueth_sr1.c

## Purpose
`icssg_prueth_sr1.c` is the platform driver for AM654 SR1.0 ICSSG Ethernet. It shares common ICSSG helpers but has a different firmware ABI, management RX channel, command path, timestamp path, queue layout, and probe/open/stop lifecycle from the newer non-SR1 driver.

## Important APIs and Data Structures
The file defines the platform driver `icssg-prueth-sr1`, SR1 `emac_netdev_ops`, SR1 firmware names, `emac_egress_buf_pool_size`, and platform data for `ti,am654-sr1-icssg-prueth`.

Important helpers include `icssg_config_sr1()`, `emac_send_command_sr1()`, `icssg_config_set_speed_sr1()`, `emac_adjust_link_sr1()`, `prueth_process_rx_mgm()`, timestamp and command-response threaded IRQ handlers, `prueth_emac_start()`, `prueth_emac_stop()`, SR1 `emac_ndo_open()`, SR1 `emac_ndo_stop()`, `emac_ndo_set_rx_mode_sr1()`, `prueth_netdev_init()`, `prueth_probe()`, and `prueth_remove()`.

## Control Flow
Probe parses available port nodes, maps MII_G_RT and MII_RT, obtains only the requested slice cores, allocates fixed-size SR1 MSMC SRAM, gets and initializes both IEP instances, creates per-port netdevs, registers netdevs, connects PHYs, and reports single or dual EMAC mode.

Netdev init allocates one visible TX queue but sets `emac->tx_ch_num = 2` internally: one data channel and one high-priority command channel. Open clears shared memory on first port, programs classifier MAC/default state, initializes TX, normal RX, and management RX channels, requests normal RX plus management response and timestamp IRQs, writes `struct icssg_sr1_config` into slice shared RAM, boots PRU and RTU firmware, configures MTU, prepares and enables RX queues, enables all TX channels and NAPI, starts PHY, increments open count, and schedules stats work.

SR1 firmware commands are transmitted as CPPI host descriptors on the highest-priority TX channel with packet type `PRUETH_PKT_TYPE_CMD`; completion is signaled by the management response IRQ after `prueth_process_rx_mgm()` pulls a response page from the management RX flow. Link changes update RGMII/IPG and send a pstate speed/duplex command. TX timestamps arrive on the management timestamp RX flow and are converted directly from the firmware-provided 64-bit nanosecond value.

Stop disables TX and PHY, disables classifier, sends a firmware shutdown command, tears down TX/RX and management RX channels, disables NAPI, cancels stats work, stops PRU/RTU firmware, frees IRQs, cleans DMA channels, and decrements open count.

## Dependencies
SR1 depends on common ICSSG classifier, stats, netdev, DMA/NAPI, timestamp config, and queue cleanup helpers declared in `icssg_prueth.h`; on MII helpers from `icssg_mii_rt.h`; on CPPI descriptor pools and K3 UDMA glue; on PRUSS remoteproc/memory resources; and on `icssg_config.h` SR1 ABI structures and constants.

## Integration Points
It shares `icssg_ethtool_ops`, common transmit/receive handlers, stats work, PHY ioctl, timestamp get/set config, and resource cleanup helpers with the non-SR1 driver. It does not register switchdev or HSR offload notifiers and does not expose XDP/AF_XDP netdev ops in this file.

## Risks
`emac_send_command_sr1()` returns the raw value from `wait_for_completion_timeout()`, so success returns a positive jiffies remainder rather than `0`; callers mostly ignore this, but error handling can be misleading. `prueth_process_rx_mgm()` prepares replacement descriptors using `&emac->rx_chns` instead of `rx_mgm_chn`, which is worth reviewing against the intended management ring. `prueth_tx_ts_sr1()` does not check for a NULL SKB after validating the cookie. Probe calls `emac_phy_connect()` without checking its return before `phy_attached_info()`. SR1 supports no switchdev mode here, so assumptions from the non-SR1 driver should not be applied.

## Test and Build Signals
Build signals include module compilation for `ti,am654-sr1-icssg-prueth` and successful linking with common ICSSG helpers. Runtime tests should cover single and dual SR1 ports, open/stop cycles, management command response completion, shutdown command completion, TX timestamp delivery, link speed changes, MII/RGMII PHY modes, multicast classifier programming, and error handling when PHY connection or management IRQ setup fails.
