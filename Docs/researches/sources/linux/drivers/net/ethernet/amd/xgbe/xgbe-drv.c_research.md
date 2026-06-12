# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-drv.c

## Purpose

This file is the netdev-facing runtime driver for AMD XGBE. It manages channel/ring allocation, open/close, IRQ and NAPI orchestration, service timers, ECC handling, PHY start/stop coordination, TX skb preparation, RX packet delivery, feature toggles, stats, VLAN hooks, restarts, power transitions, and `struct net_device_ops` registration.

## Important APIs/Data Structures

- `xgbe_get_netdev_ops()` returns `xgbe_netdev_ops`, whose handlers include open, stop, start_xmit, set_rx_mode, set_mac_address, change_mtu, tx_timeout, stats64, VLAN add/kill, setup_tc, feature fix/set/check, and hardware timestamp get/set.
- `xgbe_get_udp_tunnel_info()` returns the VXLAN UDP tunnel offload table used by the networking stack.
- Channel allocation uses `struct xgbe_channel`, per-channel TX/RX `struct xgbe_ring`, IRQ affinity masks, DMA register bases, and optional per-channel NAPI.
- Lifecycle helpers include `xgbe_alloc_memory`, `xgbe_free_memory`, `xgbe_start`, `xgbe_stop`, `xgbe_restart_dev`, `xgbe_full_restart_dev`, `xgbe_powerdown`, and `xgbe_powerup`.
- Data path helpers include `xgbe_xmit`, `xgbe_packet_info`, `xgbe_prep_tso`, `xgbe_tx_poll`, `xgbe_rx_poll`, `xgbe_rx_refresh`, and `xgbe_create_skb`.

## Control Flow

- `xgbe_open()` creates device and auto-negotiation workqueues, enables clocks, initializes work items and PTP, allocates channel/ring/descriptor memory, then calls `xgbe_start()`.
- `xgbe_start()` sets real TX/RX queue counts, initializes RSS table routing, calls hardware init, adds/enables NAPI, requests IRQs, resets and starts the PHY, enables TX/RX, clears data-path stopped state, starts netdev queues/timers, queues initial service work, and clears `XGBE_STOPPED`.
- Interrupt handling uses either a shared device IRQ or per-channel DMA IRQs. Shared IRQ work reads DMA status, schedules the appropriate NAPI, handles MMC/timestamp/MDIO MAC interrupts, delegates AN/ECC/I2C when shared, and reissues interrupts on supported hardware.
- NAPI polling cleans TX first, then processes RX. Per-channel mode uses `xgbe_one_poll`; shared mode distributes a budget across rings in `xgbe_all_poll`.
- TX xmit computes descriptor needs for TSO, checksum, VXLAN, VLAN, PTP, linear data, and fragments; stops queues if descriptors are low; prepares TSO/VLAN/timestamp state; maps the skb; reports bytes to BQL; and delegates descriptor programming to `hw_if->dev_xmit()`.
- RX polling reads descriptors through `hw_if->dev_read()`, preserves partial packet state across budget exits, builds skbs from header pages and page frags, validates MTU, sets checksum/VXLAN/VLAN/timestamp/RSS metadata, and submits packets with GRO.
- Stop/close paths stop queues and carrier, stop timers, flush work, disable VXLAN offload, disable TX/RX, stop PHY, free IRQs, remove NAPI, reset hardware, reset netdev TX queues, free memory, disable clocks, and destroy workqueues.

## Dependencies

- The file depends on `xgbe.h` and `xgbe-common.h` for private state, callback interfaces, ring structures, register bits, descriptors, and statistics.
- Kernel networking dependencies include netdev queue APIs, NAPI, BQL, GRO, VLAN helpers, VXLAN feature checks, SKB/GSO helpers, hardware timestamping, and rtnetlink locking.
- Hardware behavior is abstracted through `pdata->hw_if`, `pdata->desc_if`, `pdata->phy_if`, and `pdata->i2c_if`.
- Clock management uses `clk_prepare_enable` and `clk_disable_unprepare`; IRQ management uses devm IRQ helpers and optional affinity hints.
- ECC support is conditionally exposed through module parameters under `CONFIG_AMD_XGBE_HAVE_ECC`.

## Integration Points

- Platform/PCI setup code installs the returned netdev ops and UDP tunnel info on the net device.
- The hardware file provides the callbacks used for init/exit, descriptor IO, coalescing, feature control, stats, interrupts, RSS, VLAN, VXLAN, DCB, and TX/RX enablement.
- The descriptor file provides allocation/mapping/unmapping operations used by open/start, xmit, RX refill, TX cleanup, and stop/restart.
- PHY and AN code are driven by service work, timers, IRQ delegation, `phy_reset`, `phy_start`, `phy_stop`, and `phy_status`.
- PTP/timestamp code is initialized at open and receives TX timestamp work from MAC timestamp interrupts.

## Risks

- IRQ/NAPI coordination differs between shared IRQ, per-channel IRQ, and edge-triggered channel IRQ modes. Incorrect masking or clearing can lose RX/TX interrupts or cause storms.
- Link-down TX cleanup deliberately force-reclaims descriptors whose OWN bit may remain set. It prevents queue starvation but must not count abandoned packets as successful transmissions.
- Restart paths run under RTNL and combine stop/start with either full memory reallocation or TX/RX data cleanup. Error returns from allocation/start in restart paths are not deeply surfaced here.
- RX multi-descriptor state can span NAPI budget boundaries. Bugs in `state_saved` handling can leak skb fragments or corrupt packet assembly.
- Feature toggles for RX checksum, split header, VXLAN, RSS, and VLAN filtering can reprogram hardware while the device is running and may schedule restarts.
- Service timer polls link every 100 ms while carrier is up and 1 second while down; this improves failure detection but increases active polling work.
- ECC threshold handling can disable ECC interrupts or stop the device depending on corrected/detected error counts.

## Test/Build Signals

- Build signal: netdev ops, UDP tunnel info, NAPI, hwtstamp, and optional netpoll hooks must match the kernel API in use.
- Open/close signal: repeated `ip link set up/down` should allocate/free workqueues, clocks, IRQs, NAPI, rings, and descriptors cleanly.
- TX signal: BQL accounting, queue stop/wake, TSO, checksum, VLAN, VXLAN, PTP timestamp, fragmented skb, and link-down force cleanup are core paths to exercise.
- RX signal: checksum offload, GRO, split headers, VLAN stripping, RSS hash, tunneled packets, timestamp context descriptors, jumbo MTU validation, and RX refill should be verified.
- Interrupt signal: shared IRQ and per-channel IRQ configurations should both schedule NAPI and re-enable interrupts without losing RBU/TI/RI events.
- Fault signal: TX timeout, fatal bus error, ECC DED threshold, MTU change, and feature toggles should restart or stop the device as intended.
