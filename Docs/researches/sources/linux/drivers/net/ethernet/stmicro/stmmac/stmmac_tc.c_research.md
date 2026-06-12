# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_tc.c

## Purpose

This file implements hardware traffic-control offloads for STMMAC MACs. It covers RX parser `u32` filters, flower L3/L4 filters, VLAN and EthType queue routing, CBS, taprio/EST, ETF/TBS, capability queries, and mqprio/FPE mapping for supported MAC generations.

## Important APIs/data structures

The exported operation tables are `dwmac4_tc_ops` and `dwmac510_tc_ops`. Internal state uses `stmmac_tc_entry` for flexible RX parser entries, `stmmac_flow_entry` for L3/L4 flower filters, `stmmac_rfs_entry` for queue routing filters, and `priv->est` for EST/taprio gate control lists.

Important setup entry points in the ops tables include `.init`, `.setup_cls_u32`, `.setup_cbs`, `.setup_cls`, `.setup_taprio`, `.setup_etf`, `.query_caps`, and `.setup_mqprio`.

## Control flow

`tc_init()` sizes and allocates flow tables from DMA capabilities, initializes routing-filter accounting, and configures flexible RX parser capacity when available. `tc_setup_cls_u32()` translates one-key `u32` filters into RX parser entries, including fragmented entries for unaligned offsets, and programs hardware with `stmmac_rxp_config()`.

Flower setup first tries L3/L4 filters, then EthType routing, then VLAN priority routing. Drop actions are supported for L3/L4 by inverting hardware filter behavior. Delete paths find entries by cookie and clear corresponding hardware filters or routes.

CBS validates queue/capability constraints, switches queues between DCB and AVB modes, converts qdisc slopes/credits to hardware units, and calls `stmmac_config_cbs()`. Taprio validates EST width/depth, builds the gate control list, calculates base time against PTP time, configures EST, and maps frame preemption classes. ETF toggles TBS on queues that advertise availability. mqprio either rejects unsupported MACs or maps Linux traffic classes to real TX queues and FPE classes on DWMAC5.10.

## Dependencies

The file depends on TC classifier/qdisc APIs, flow dissectors, gact action helpers, STMMAC common/DWMAC4/DWMAC5 headers, DMA capability bits, PTP time operations, EST configuration, FPE mapping, and hardware callback wrappers.

## Integration points

The netdev TC setup path calls through STMMAC hardware-interface ops to these functions. PTP integration is required for taprio base-time calculation. FPE integration is used by taprio and mqprio. Selftests exercise RX parser, L3/L4 filters, and ETF/TBS paths.

## Risks

Many paths rely on hardware capability fields; wrong capability discovery can expose unsupported offloads. Flower parser support is narrow: IPv4 address and TCP/UDP port keys, full masks in routing filters, and drop-oriented actions. RSS blocks flower filtering. EST configuration has strict range checks on gate intervals, masks, cycle time, and table depth; time adjustment in PTP must coordinate with EST state. Error rollback is important for queue modes, EST disable, and mqprio reset.

## Test/build signals

Build requires TC and STMMAC hardware-interface definitions. Runtime signals include successful TC offload commands, `tc_query_caps()` responses for mqprio/taprio, hardware filter effects on loopback tests, CBS queue logs, taprio stats, ETF enable logs, and correct `-EOPNOTSUPP` when capability bits are absent.
