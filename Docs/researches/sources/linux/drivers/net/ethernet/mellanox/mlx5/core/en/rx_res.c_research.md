# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rx_res.c

## Purpose
Owns mlx5e RX receive resources: default and auxiliary RSS contexts, per-channel direct RQTs/TIRs, optional PTP TIR/RQT, packet merge state, and activation redirects to live channel RQs.

## Important APIs and Data Structures
Defines private `struct mlx5e_rx_res` with device pointer, feature flags, maximum channels, drop RQN, packet merge state/semaphore, RSS contexts and live RQN arrays, direct channel resources, and PTP resources. Exports create/destroy, TIRN/RQTN getters, channel activate/deactivate, XSK update, RSS management/configuration wrappers, packet merge update, hash getter, and TLS TIR creation.

## Control Flow
Creation allocates RQN arrays, initializes default RSS with full TIRs, creates per-channel direct RQTs/TIRs pointing to the drop RQ, and creates PTP resources. Channel activation records regular or XSK RQNs, enables all RSS contexts, redirects direct RQTs per channel, and redirects PTP if present. Deactivation sends RSS and direct/PTP RQTs back to the drop RQ. Packet merge updates are serialized by a rwsem and applied to RSS and direct TIRs.

## Dependencies
Includes `rx_res.h`, `channels.h`, and `params.h`. Depends on `rss.c`, `rqt.c`, TIR builders, channel RQN accessors, XSK channel detection, mlx5 core logging, and packet merge structures.

## Integration Points
Central RX resource object used by channel lifecycle, flow steering, TLS acceleration, RSS ethtool operations, XSK updates, PTP RX, and RX health diagnostics.

## Risks
Activation must keep `rss_rqns`, optional `rss_vhca_ids`, `rss_nch`, and direct RQT redirects synchronized with channel state. Packet merge updates can partially fail across many TIRs. Additional RSS contexts may block destroy through refcounts.

## Test/Build Signals
Build validates RSS/RQT/TIR/channel interfaces. Runtime signals include interface open/close, channel count changes, XSK queue toggles, PTP RX enablement, packet merge changes, TLS RX TIR creation, and ethtool RSS operations.
