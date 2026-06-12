# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_dev.h

## Purpose
`hinic_dev.h` defines the primary software state for the HiNIC netdev driver and devlink private data. It is the central shared header for netdev, TX/RX, ethtool, SR-IOV, debugfs, and devlink integration.

## Important APIs/data structures
The central type is `struct hinic_dev`, containing the `net_device`, `hinic_hwdev`, queue counts/depths, flags, VLAN bitmap, RX mode work, TX/RX queue arrays, RSS configuration, interrupt coalescing arrays, SR-IOV info, loopback-test state, debugfs dentries, devlink pointer, and link extended-state booleans. `enum hinic_flags` defines link/interface/RSS/loopback bits. `struct hinic_intr_coal_info`, `struct hinic_rss_type`, `enum hinic_rss_hash_type`, and `struct hinic_devlink_priv` support ethtool and devlink subsystems.

## Control flow
This header does not execute logic, but it defines the mutable state used by runtime paths. Netdev open/close and ethtool paths read and update flags, queue depths, RSS state, and coalescing settings. Debugfs stores per-object references in `struct hinic_debug_priv`. Devlink health and firmware update paths use `struct hinic_devlink_priv`.

## Dependencies
The header includes Linux netdevice, semaphore, workqueue, and bitops headers plus local hardware, TX, RX, and SR-IOV headers. It assumes the HiNIC hardware abstraction types are available from `hinic_hw_dev.h`.

## Integration points
`netdev_priv(netdev)` is expected to point to `struct hinic_dev` in ethtool and debugfs code. Devlink private data stores a `struct hinic_hwdev` and health reporters. TX/RX code owns queue arrays referenced by debugfs and statistics paths.

## Risks
Because this state is shared across many subsystems, lifetime and locking must be preserved when adding fields. Queue, RSS, and coalescing arrays are accessed by ethtool and open/close paths, so resizing requires synchronization. The link extended-state booleans drive user-visible ethtool link diagnostics.

## Test/build signals
Compilation of HiNIC objects validates structure member availability. Runtime signals include successful netdev allocation, ethtool operations, RSS configuration, interrupt coalescing, loopback tests, debugfs entry creation, and devlink health reporter setup.
