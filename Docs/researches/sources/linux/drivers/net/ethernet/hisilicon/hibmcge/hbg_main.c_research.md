# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_main.c

## Purpose
Contains the HIBMCGE PCI driver, netdev operations, probe/shutdown/module lifecycle, MAC address filter management, delayed service work, and top-level initialization sequence.

## Important APIs/Data Structures
Defines `hbg_netdev_ops`, PCI id table/driver, module init/exit, and helpers for open/stop, RX mode, MAC address, MTU, TX timeout, stats64, service scheduling, PCI resource setup, MAC filter init, and user default pause state.

## Control Flow
Probe allocates an Ethernet device, maps PCI BAR0, initializes hardware through event/init, IRQ, MDIO/PHY, MAC filter, delayed work, debugfs, and user defaults, then configures netdev features, MTU bounds, MAC address, ethtool ops, and registers the netdev. Open initializes TX/RX rings, enables IRQ/MAC/queue, and starts PHY. Stop reverses PHY, queue, MAC, IRQ, and rings, then resets/rebuilds hardware to clear FIFOs. Service work handles scheduled resets, NP link repair, diagnostic pushes, periodic stats dumps, and reschedules itself every second.

## Dependencies
Depends on PCI, netdevice, PHY, VLAN feature flags, HIBMCGE hardware/IRQ/MDIO/TXRX/ethtool/debugfs/error/diagnose modules.

## Integration Points
This is the central integration point for all HIBMCGE components and the kernel PCI/netdev subsystems. It installs PCI error handlers through module init and owns netdev operations visible to the stack.

## Risks
Open/stop ordering must keep hardware, IRQs, NAPI, and PHY consistent. MAC filter overflow toggles promiscuous hardware behavior. Service work races with shutdown/reset unless devm cancellation and state bits are correct.

## Test/Build Signals
Signals include PCI probe success for Huawei device `0x3730`, netdev registration, successful open/close, periodic service operation, ethtool stats, and clean shutdown/module unload.
