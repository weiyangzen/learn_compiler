# Research: sources/linux/net/802/fc.c

## Purpose
This file provides generic Fibre Channel netdevice setup and header construction helpers for Linux network devices that expose FC-style link-layer framing.

## Important APIs/data structures
- `fc_header()` is the `header_ops.create` implementation.
- `fc_header_ops` installs the header creation callback.
- `fc_setup()` initializes `struct net_device` defaults for FC devices.
- `alloc_fcdev()` allocates a named `fc%d` netdevice and is exported.

## Control flow
When a driver calls `alloc_fcdev()`, `alloc_netdev()` invokes `fc_setup()` to initialize type, header length, MTU, address length, queue length, flags, and broadcast address. On transmit header construction, `fc_header()` pushes an FC header. For IPv4 and ARP it also pushes an 802.2 SNAP-style LLC header with the EtherType. Source address comes from the provided address or device address. If destination is present, it is copied and the header length is returned; otherwise a negative length indicates unresolved destination.

## Dependencies
The file depends on netdevice, skb, FC device header definitions, ARP integration, and export infrastructure.

## Integration points
FC network drivers use `alloc_fcdev()` instead of open-coding netdevice defaults. The IPv4/ARP stack calls `dev->header_ops->create` when building frames.

## Risks
The function special-cases only IPv4 and ARP for SNAP encapsulation, so other protocols receive only the FC header. Incorrect `dev->addr_len` or insufficient skb headroom would corrupt header construction. The setup assumes broadcast-capable FC semantics and a fixed MTU of 2024.

## Test/build signals
Build requires `CONFIG_NET_FC`. Runtime validation includes FC driver allocation, ARP/IPv4 frame header bytes, unresolved-neighbour negative header length, and exported symbol resolution for drivers.
