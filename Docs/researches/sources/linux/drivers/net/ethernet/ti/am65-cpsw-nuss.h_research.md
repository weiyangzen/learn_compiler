# Research: sources/linux/drivers/net/ethernet/ti/am65-cpsw-nuss.h

## Purpose
- Defines the shared state, constants, helper macros, and exported interfaces for the AM65 CPSW NUSS Ethernet driver family.
- Acts as the contract between the core NUSS implementation, QoS support, switchdev support, ethtool code, and CPTS timestamp integration.

## Important APIs/Data Structures
- `struct am65_cpsw_slave_data` stores per-port MAC slice, PHY mode, port OF node, PHY/SerDes handles, pause settings, MAC address, port VLAN, and phylink state.
- `struct am65_cpsw_port` represents one external CPSW port, including MMIO bases, netdev, timestamp state, QoS state, devlink port, XDP program, XDP RX queue registrations, and suspend VLAN context.
- `struct am65_cpsw_common` is the root device state: device pointers, MMIO bases, port array, host port, ALE, DMA channel counts and channels, CPTS, QoS global flags, EMAC/switch-mode flags, bridge membership, devlink, notifier block, switch ID, and ALE suspend context.
- `struct am65_cpsw_tx_chn`, `struct am65_cpsw_rx_chn`, and `struct am65_cpsw_rx_flow` model K3 UDMA channels, descriptor pools, NAPI instances, IRQs, pacing timers, and RX page pools.
- `struct am65_cpsw_tx_swdata` and `struct am65_cpsw_swdata` are descriptor software-data payloads for TX and RX ownership tracking.
- Helper macros map netdevs and NAPI objects back to driver state, such as `am65_ndev_to_common()`, `am65_common_get_port()`, `am65_cpsw_napi_to_rx_flow()`, and `am65_cpsw_napi_to_tx_chn()`.
- Public prototypes are `am65_cpsw_nuss_set_p0_ptype()`, `am65_cpsw_nuss_update_tx_rx_chns()`, and `am65_cpsw_port_dev_check()`.

## Control Flow
- The header itself has no executable control flow, but its structure layout drives the core driver's lifecycle: probe fills `am65_cpsw_common`, port discovery fills `am65_cpsw_port`, open creates RX/TX channel resources, and datapath code stores packet ownership in descriptor software data.
- Conditional behavior is expressed through constants and fields: `AM65_CPSW_IS_CPSW2G()` distinguishes single-port devices, `quirks` selects hardware workarounds, and `is_emac_mode`/`br_members` control switchdev mode decisions.

## Dependencies
- Includes Linux Ethernet, kernel, module, netdevice, phylink, platform-device, K3 ring accelerator, devlink, and XDP headers.
- Includes `am65-cpsw-qos.h`, making `struct am65_cpsw_qos` part of every port object.
- Forward-declares `struct am65_cpts` to avoid requiring CPTS internals in NUSS users.

## Integration Points
- `am65-cpsw-nuss.c` owns allocation, initialization, and mutation of nearly every structure defined here.
- `am65-cpsw-qos.c` consumes `common`, `port`, QoS, channel, and host-port fields to program traffic-control offloads and link-state effects.
- `am65-cpsw-switchdev.c` consumes `common`, `port`, `slave`, and bridge-mode fields to program ALE switch offloads.
- `am65-cpts.h` functions are stored through `common->cpts` and invoked by core and QoS code.
- External ethtool support is connected through `extern const struct ethtool_ops am65_cpsw_ethtool_ops_slave`.

## Risks
- Structure fields are shared across several compilation units without opaque accessors; changes to layout or meaning can easily break QoS, switchdev, or ethtool assumptions.
- Descriptor software-data structures must fit within `AM65_CPSW_NAV_SW_DATA_SIZE`; the C file enforces this with build-time checks.
- `AM65_CPSW_MAX_QUEUES` bounds TX queues, RX flows, and XDP RXQ arrays; queue-count updates must remain within this limit.
- The header includes duplicate-looking register constants indirectly through QoS headers, so macro-name changes should be checked for collisions.

## Test/Build Signals
- Build signals include all users compiling with a consistent definition of `struct am65_cpsw_common` and no descriptor software-data size assertion failures.
- Runtime signals include correct netdev-to-port mapping, correct NAPI-to-channel mapping, and stable behavior when queue counts, switch mode, XDP programs, and QoS state are changed.
