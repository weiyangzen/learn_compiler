# Research: sources/linux/drivers/net/can/vcan.c

## Purpose
Implements the virtual CAN rtnetlink link type `vcan`. It provides a software-only CAN netdevice used for local testing and simulation, with support for classic CAN, CAN FD, and CAN XL MTUs and optional driver-level echo testing.

## Important APIs/data structures
The primary API is the registered `rtnl_link_ops` named `vcan`. The private data is `struct can_ml_priv`, installed through `can_set_ml_priv()`. Netdevice operations are `vcan_tx()` and `vcan_change_mtu()`. The module parameter `echo` enables driver-level echo, causing `IFF_ECHO` to be set and `can_create_echo_skb()`/`vcan_rx()` to simulate standard CAN interface echo behavior.

## Control flow
Module init registers the `vcan` link kind. Link creation calls `vcan_setup()`, which configures ARPHRD_CAN, CAN XL default MTU, no hardware header, no queue, `IFF_NOARP`, CAN multi-length private state, capabilities derived from MTU, optional `IFF_ECHO`, netdev ops, ethtool ops, and automatic netdev freeing. Transmit validates the CAN skb, updates TX stats, timestamps the skb, and either relies on CAN-core loopback accounting when `echo` is off or clones an echo skb and feeds it through `vcan_rx()` when `echo` is on. MTU changes are rejected while the interface is up and accepted only for CAN, CAN FD, or valid CAN XL device MTUs.

## Dependencies
It depends on rtnetlink link registration, netdevice APIs, SocketCAN skb validation and data-length helpers, CAN multi-length support, ethtool timestamp info, and optional CAN echo skb helpers.

## Integration points
Userspace creates devices with `ip link add dev vcanX type vcan`. The CAN networking stack uses it as a normal CAN netdevice with no physical bus. CAN ML capability bits are updated whenever MTU changes, letting higher layers know whether classic, FD, and XL frame sizes are supported.

## Risks
The `echo` module parameter changes driver behavior and flags at setup time, so tests that expect CAN-core loopback versus driver echo must account for module loading options. MTU cannot be changed while the device is up. With echo disabled, RX stats for looped packets are counted without actually reinjecting the skb from this driver because CAN core has already handled echo.

## Test/build signals
Build signals include successful compilation as the `vcan` rtnetlink module. Runtime signals include module init logs, optional echo-enabled log, successful `ip link add ... type vcan`, accepted/rejected MTU changes for CAN/CAN FD/CAN XL, TX/RX statistic increments on local sends, software timestamp availability through ethtool, and link-type unregistration on module exit.
