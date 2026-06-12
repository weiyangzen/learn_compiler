# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/reporter_rx.c

## Purpose
Implements the mlx5e RX devlink health reporter. It diagnoses, dumps, and recovers receive queues, internal control SQs, PTP RQs, and RX resource TIR/RQT state after CQE errors, timeouts, or unhealthy queue events.

## Important APIs and Data Structures
Exports reporter entry points such as `mlx5e_reporter_rx_create`, `mlx5e_reporter_rx_destroy`, `mlx5e_reporter_rx_timeout`, `mlx5e_reporter_rq_cqe_err`, `mlx5e_reporter_icosq_cqe_err`, `mlx5e_reporter_icosq_suspend_recovery`, and `mlx5e_reporter_icosq_resume_recovery`. It uses `devlink_health_reporter_ops`, `mlx5e_err_ctx`, `mlx5e_rq`, `mlx5e_icosq`, `mlx5e_channel`, and `mlx5e_rx_res`. Static helpers format queue SW state arrays and query hardware RQ state through mlx5 command interfaces.

## Control Flow
Error notification builds an error context and reports it to devlink. Recovery dispatches by context type: ICOSQ CQE errors flush and reset the ICOSQ, RQ CQE errors recover the RQ path, and timeouts reopen affected channels or queues under the driver state lock. Diagnosis walks channels, RQs, ICOSQs, PTP resources, direct TIRs, and RSS TIRs and emits nested `devlink_fmsg` objects. Dump paths either dump a context-specific queue or all RX queues.

## Dependencies
Includes `health.h`, `params.h`, `txrx.h`, `devlink.h`, `ptp.h`, and `lib/tout.h`, plus netdev locking. It depends on mlx5 core queue state commands, channel open/close helpers, devlink health formatting, timeout polling helpers, and RSS/RX resource accessors.

## Integration Points
Registered as the RX devlink reporter on `mlx5e_priv`. Other RX code calls the exported report functions when completions or watchdogs detect failures. RX resource diagnostics integrate with `rx_res`, `rss`, and TIR/RQT state to expose steering targets to devlink.

## Risks
Recovery operates on live queues and must coordinate with netdev state changes; lock ordering and channel lifetime are critical. Partial hardware failures can leave diagnostic output valid while recovery fails. PTP and ICOSQ paths are separate from regular RQs, so regressions can hide in less common queue types.

## Test/Build Signals
Build requires devlink health, mlx5e RX, PTP, and timeout helper symbols. Runtime signals are devlink health reporter creation, successful queue dumps, recovery return codes, and absence of queue state WARNs during injected CQE error or timeout tests.
