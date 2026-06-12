# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/ptp.c

## Purpose
Implements the dedicated mlx5e PTP channel for TX port timestamping and optional PTP RX steering. It opens special TX SQs with timestamp CQ destinations, tracks metadata until port timestamp CQEs arrive, reports skb hardware timestamps, and manages RX flow-steering rules for PTP traffic.

## Important APIs/Data Structures
Internal structures include `mlx5e_ptp_fs` for RX steering rules, `mlx5e_ptp_params` for derived queue params, metadata pending trackers, and timestamp CQE pending lists. Public APIs open/close/activate/deactivate the PTP channel, get PTP RQ number, allocate/free RX FS storage, manage RX FS rules, track metadata, and handle skb timestamp callbacks.

## Control Flow
Open allocates the PTP channel, sets TX/RX state from params, registers NAPI, builds PTP-specific params, and opens CQs/SQs/RQ. TX opens one PTP SQ per TC plus normal and timestamp CQs; each SQ allocates metadata freelist/map and pending-list state. NAPI polls regular TX completions, timestamp CQs, and RX CQ. Timestamp CQ handling maps WQE counter metadata to skb, delivers port timestamp when both DMA and port timestamps are present, returns metadata to freelist, and reports unhealthy SQs if CQEs are lost or timestamp deltas are too large. Activation enables NAPI, activates TX/RX queues, installs RX rules, and schedules polling.

## Dependencies
Depends on `en/ptp.h`, health reporting, TX/RX helpers, params builders, traffic-type redirect helpers, NAPI, netdev queue/NAPI association, workqueues, spinlocks, and mlx5 timestamp translators.

## Integration Points
TX path uses `mlx5e_use_ptpsq()` from the header to route eligible skbs. RX FS redirects UDP v4/v6 PTP event port and L2 ETH_P_1588 traffic to the PTP TIR. Health reporters consume unhealthy PTP SQ reports.

## Risks
Metadata map/freelist correctness is critical; lost or late timestamp CQEs can exhaust metadata and trigger recovery. The skb control buffer is reused and must be cleared after timestamp delivery. RX FS management rejects inconsistent add/remove attempts when channel state does not match requested rule state.

## Test/Build Signals
Runtime tests should include PTP TX timestamp delivery, missing/late timestamp CQEs, PTP RX steering enable/disable, channel open/close with TX-only and RX-only states, and health recovery paths. Build depends on PTP classify and mlx5 flow-steering helpers.
