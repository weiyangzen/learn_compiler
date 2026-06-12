# Research: sources/linux/net/hsr/hsr_slave.h

## Purpose

`hsr_slave.h` is the internal interface for HSR/PRP slave-port management and RX-handler lookup. It gives other HSR code a small API for adding/removing ports, checking whether a netdevice is already an HSR slave, and resolving `struct hsr_port` from RX handler data under the proper lock.

## Important APIs and Data Structures

- `hsr_add_port()` attaches a master, slave, or interlink port to an HSR instance.
- `hsr_del_port()` detaches and frees a port.
- `hsr_port_exists()` checks whether a netdevice uses the HSR RX handler.
- `hsr_port_get_rtnl()` returns `rx_handler_data` with RTNL held.
- `hsr_port_get_rcu()` returns `rx_handler_data` under RCU read-side protection.
- `hsr_invalid_dan_ingress_frame()` exposes HSR ingress protocol validation.

## Control Flow

The inline lookup helpers first call `hsr_port_exists()` and then dereference `dev->rx_handler_data` through either `rtnl_dereference()` or `rcu_dereference()`. This keeps callers explicit about whether they are in RTNL-controlled setup/teardown code or packet receive paths.

## Dependencies

The header depends on skb and netdevice types, rtnetlink lock assertions, RCU dereference helpers, and `hsr_main.h` for `struct hsr_priv`, `struct hsr_port`, and `enum hsr_port_type`.

## Integration Points

`hsr_slave.c` implements the declared APIs. Packet receive code uses `hsr_port_get_rcu()`, while configuration and teardown paths can use `hsr_port_get_rtnl()`. Device creation and deletion paths in the HSR control plane call `hsr_add_port()` and `hsr_del_port()`.

## Risks

Using the wrong accessor for the current locking context can create stale pointer or lockdep issues. `hsr_port_exists()` is the guard that distinguishes HSR RX handler data from unrelated handler data, so callers should not bypass it. The protocol validation helper only tests HSR/PRP EtherTypes and does not prove the full frame is well formed.

## Test and Build Signals

Build signals include clean inclusion from HSR device, slave, forwarding, and netlink code without duplicate private definitions. Runtime signals include lockdep-clean use of `hsr_port_get_rtnl()` under RTNL and `hsr_port_get_rcu()` in receive paths, plus correct detection of already-enslaved devices.
