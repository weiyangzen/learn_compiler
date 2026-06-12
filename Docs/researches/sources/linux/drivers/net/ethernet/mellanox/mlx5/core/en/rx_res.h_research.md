# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rx_res.h

## Purpose
Declares the RX resource manager API used by mlx5e channel lifecycle, flow steering, RSS configuration, and acceleration paths.

## Important APIs and Data Structures
Defines `MLX5E_MAX_NUM_RSS`, opaque `struct mlx5e_rx_res`, and `enum mlx5e_rx_res_features` for inner flow table support, PTP, multi-vHCA, and self-loopback blocking. Public APIs cover setup, teardown, direct/RSS/PTP TIRN and RQTN getters, activation/deactivation, XSK updates, RSS RXFH and hash-field configuration, packet merge changes, RSS context lifecycle/count/index/get, channel-count updates, current hash access, and TLS TIR creation.

## Control Flow
The header describes caller sequencing: create resources before channels are active, activate when channels expose RQNs, optionally update XSK/RSS/packet merge while running, deactivate before channel teardown, and destroy after all RSS users release references.

## Dependencies
Includes `rqt.h`, `tir.h`, `fs.h`, and `rss.h`, and forward-declares channel and RSS hash structures. Consumers rely on mlx5 traffic-type enums and packet merge types from included headers.

## Integration Points
Included by flow steering, reporters, channel code, ethtool configuration, TLS acceleration, and PTP receive paths to obtain hardware steering targets.

## Risks
Index parameters are trusted by many getters and configuration wrappers; invalid indices return errors or can trigger warnings depending on the function. Feature flags must match hardware capabilities and caller expectations.

## Test/Build Signals
Compile-time signal is consistent use of the opaque API. Runtime signal is successful open/close, RSS context add/remove, PTP/TLS/XSK operation, and devlink RX diagnostics reading valid TIR/RQT numbers.
