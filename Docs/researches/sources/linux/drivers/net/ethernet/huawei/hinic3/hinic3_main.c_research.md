# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_main.c

## Purpose
Implements the NIC auxiliary driver lifecycle: netdev allocation, NIC software initialization, queue object allocation, default feature setup, event handling, netdev registration, remove cleanup, and module init/exit.

## Important APIs/Data Structures
Main objects are `struct hinic3_nic_dev`, `struct net_device`, `struct hinic3_intr_coal_info`, and auxiliary driver `hinic3_nic_driver`. Static helpers initialize interrupt coalescing, TX/RX queue arrays, RSS/default MAC, workqueues, feature bits, link status, and firmware event handling.

## Control Flow
Module init registers the PCI lower layer, then the auxiliary NIC driver. Auxiliary probe verifies NIC support, registers event callback, resets NIC resources, allocates a multiqueue Ethernet netdev, initializes NIC state and IO, sets RSS/MAC/queues, assigns netdev and ethtool ops, initializes features, programs hardware feature defaults, starts periodic work, marks carrier off, and registers the netdev. Remove unregisters netdev, stops work, disables features, uninitializes software/IO, and frees netdev.

## Dependencies
Depends on lower-layer auxiliary APIs, common firmware commands, HWIF identity, NIC config, NIC IO, RSS, RX, TX, netdevice, and etherdevice helpers.

## Integration Points
`hinic3_lld.c` creates the auxiliary device consumed here. `hinic3_netdev_ops.c` and `hinic3_ethtool.c` provide operation tables. `hinic3_filter.c` supplies RX mode work. Firmware events are delivered through `hinic3_adev_event_register()` and update carrier state or log module errors.

## Risks
Probe unwind is long and must keep feature disable, periodic work, MAC deletion, RSS cleanup, and queue frees ordered. VF MAC behavior intentionally uses random addresses and tolerates `-EADDRINUSE` when PF has configured the VF MAC. Periodic work reports TX timeout fault events every second when flagged.

## Test/Build Signals
Successful module load, auxiliary probe, netdev registration, ethtool ops, and carrier changes are broad signals. VF migration/MAC tests and probe failure injection would cover important branches.
