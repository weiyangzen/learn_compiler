# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rss.c

## Purpose
Implements mlx5e RSS contexts: hash parameters, indirection table ownership, RQT backing, indirect and inner TIR creation, runtime enable/disable, and ethtool RX flow hash configuration.

## Important APIs and Data Structures
Defines private `struct mlx5e_rss` with hash config, indirection state, traffic-type hash fields, normal and inner TIR arrays, an RQT, device pointer, params, enabled flag, and refcount. Exports RSS init/cleanup, refcount helpers, TIR/RQT getters, lazy TIR obtain, enable/disable, packet merge updates, `get_rxfh`/`set_rxfh`, hash-field get/set, and uniform indirection setup.

## Control Flow
Initialization allocates the RSS object and indirection table, creates a drop-pointing RQT, then optionally creates indirect TIRs for every traffic type and inner TIRs when supported. Enable redirects the RQT to channel RQNs; disable redirects it to the drop RQ. RXFH updates copy the old RSS state, validate hash function, update key/table/symmetric flags, apply changed indirection to hardware if enabled, update TIR RSS contexts, and roll back software state if RQT redirect fails.

## Dependencies
Uses `rqt.h`, `tir.h`, `fs.h`, netdev RSS key helpers, ethtool RSS hash constants, TIR builder APIs, mlx5 traffic type constants, packet merge parameters, and mlx5 core device logging.

## Integration Points
Owned by `rx_res.c`, which creates default and auxiliary RSS contexts and supplies live RQNs. `reporter_rx.c` queries RSS TIRNs for diagnostics. EtHTool-facing RX resource configuration reaches this file through `rx_res` wrappers.

## Risks
Partial TIR updates can leave normal and inner TIRs briefly inconsistent; code attempts rollback only for hash-field failures. Refcounted cleanup can fail with `-EBUSY`, so callers must coordinate external users. Changing indirection while enabled depends on a valid current RQN array.

## Test/Build Signals
Build requires TIR builder and RQT symbols. Runtime signals include RSS context creation, ethtool `-x/-X/-n/-N` behavior, inner RSS flow table support, packet merge toggles, and dev warnings on failed TIR/RQT updates.
