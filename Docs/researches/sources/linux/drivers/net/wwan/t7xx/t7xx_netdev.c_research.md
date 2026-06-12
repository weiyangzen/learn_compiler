# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_netdev.c

## Purpose
This file implements the t7xx CCMNI network-device integration on top of DPMAIF and the Linux WWAN rtnetlink framework. It exposes WWAN netdev links, maps SKBs between netdev and DPMAIF queues, manages NAPI for receive queues, and reacts to modem state transitions.

## Important APIs/data structures
Public entry points are `t7xx_ccmni_init` and `t7xx_ccmni_exit`. Important structures are `struct t7xx_ccmni_ctrl`, which owns DPMAIF callbacks, registered CCMNI instances, NAPI state, WWAN registration state, and FSM notifier, and `struct t7xx_ccmni`, which maps a single netdev to an IP MUX/session index. The file provides `ccmni_netdev_ops` and `ccmni_wwan_ops` for netdev and WWAN core integration.

## Control flow
On init, the file allocates controller state, initializes DPMAIF with callbacks, wires NAPI objects to RX queues using a dummy netdev, and registers an FSM notifier. When the modem reaches ready, it registers WWAN ops and starts any open netdevs/NAPI. Transmit validates MTU/headroom, records the netif index in `T7XX_SKB_CB`, and calls `t7xx_dpmaif_tx_send_skb`. Receive callbacks choose the CCMNI instance by `netif_idx`, set IPv4/IPv6 protocol, deliver through GRO, and update stats. Exception/stop states disable TX and NAPI around DPMAIF state callbacks.

## Dependencies
It depends on Linux netdev, NAPI, PM runtime, WWAN, packet scheduling, IPv6, DPMAIF RX/TX headers, PCI device state, port proxy, and FSM state monitor.

## Integration points
The WWAN core creates default and user-requested links through `wwan_register_ops`. DPMAIF calls `recv_skb` and `state_notify` callbacks. The FSM notifier bridges modem state changes into DPMAIF and netdev carrier/queue state.

## Risks
NAPI enable increments runtime PM usage before scheduling and relies on poll completion to drop it; incorrect poll behavior can leak PM references. Queue state callbacks currently operate on `ccmni_inst[0]`, so multi-link TX queue handling is narrow. TX drops packets if headroom is insufficient or MTU changes, making caller SKB preparation important.

## Test/build signals
Signals include WWAN netdev creation after modem ready, successful IPv4/IPv6 receive via GRO, TX queue stop/wake under DPMAIF budget pressure, NAPI disable on modem exception, and clean unregister on driver removal.
