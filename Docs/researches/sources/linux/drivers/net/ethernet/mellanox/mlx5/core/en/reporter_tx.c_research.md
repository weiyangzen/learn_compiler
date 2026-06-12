# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/reporter_tx.c

## Purpose
Implements the mlx5e TX devlink health reporter. It handles transmit SQ CQE errors, transmit timeout recovery, PTP SQ unhealthy reports, diagnostics, and devlink dumps for send queues.

## Important APIs and Data Structures
Exports `mlx5e_reporter_tx_create`, `mlx5e_reporter_tx_destroy`, `mlx5e_reporter_tx_err_cqe`, `mlx5e_reporter_tx_timeout`, and `mlx5e_reporter_tx_ptpsq_unhealthy`. Key structures include `devlink_health_reporter_ops`, `mlx5e_txqsq`, `mlx5e_ptpsq`, `mlx5e_tx_timeout_ctx`, and `mlx5e_err_ctx`. Static helpers reset SQ consumer/producer counters, wait for SQ flush, and format SQ software state.

## Control Flow
Error CQE handling builds a TX error context and asks devlink health to recover. Recovery branches by context: normal SQ errors disable and reopen the SQ/channel path, timeouts recover from a timeout context, and PTP SQ health events use the PTP-specific recovery path. Diagnostic and dump functions walk channels, traffic classes, regular SQs, and PTP SQs, emitting queue identifiers, states, counters, and CQ information.

## Dependencies
Uses `health.h`, `en/ptp.h`, `en/devlink.h`, `lib/tout.h`, and netdev locking. It depends on mlx5e channel lifecycle helpers, SQ state and flush logic, devlink fmsg formatting, PTP queue helpers, and hardware queue state transitions.

## Integration Points
Registered under `mlx5e_priv` as the TX health reporter. TX completion and watchdog code call the exported report functions. PTP timestamping code reports unhealthy PTP SQs through this file. Devlink users consume the reporter's diagnose, dump, and recover hooks.

## Risks
TX recovery must avoid racing with interface close, channel rebuilds, and PTP queue teardown. Resetting SQ counters without a successful flush can hide outstanding work or cause descriptor accounting mismatches. Dumping all SQs can be expensive on high queue-count configurations.

## Test/Build Signals
Build requires devlink health and mlx5e TX/PTP support. Useful runtime signals include successful reporter registration, devlink `health diagnose`/`dump` output, recovery return codes after injected CQE errors, and no stuck-netdev watchdog after timeout recovery.
