# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/setup.c

## Purpose

This file creates, validates, activates, deactivates, and destroys the XSK-specific RX and TX queue objects for an mlx5e channel. It is the queue lifecycle half of AF_XDP support, while `pool.c` owns pool binding and steering transitions.

## Important APIs/Data Structures

- `mlx5e_validate_xsk_param` verifies XSK chunk size bounds and that selected RQ mode can support linear SKBs with XSK geometry.
- `mlx5e_open_xsk` opens the XSK RQ CQ, XSK RQ, XSK SQ CQ, and dedicated XSK XDPSQ.
- `mlx5e_close_xsk` tears those objects down and clears `c->xskrq` and `c->xsksq`.
- `mlx5e_activate_xsk` and `mlx5e_deactivate_xsk` toggle `MLX5E_RQ_STATE_ENABLED` under ICOSQ recovery suspension.
- Internal helpers initialize `struct mlx5e_rq` fields for XSK and open the RQ through the generic `mlx5e_open_rq`.

## Control Flow

Validation first checks the XSK parameter exists, enforces chunk size between the driver minimum and `PAGE_SIZE`, then delegates to MPWRQ or legacy RQ validation. Opening builds CQ parameters from the channel, validates XSK parameters, opens RX CQ and RQ, opens TX CQ, opens a dedicated XSK XDP SQ, and sets the channel XSK state bit. Close clears the channel state, synchronizes with NAPI, closes RQ/CQs/SQ, and zeroes the queue structures. Activation and deactivation suspend ICOSQ recovery around RQ state changes to prevent recovery from racing queue state.

## Dependencies

The file depends on `setup.h`, `en/params.h`, `en/txrx.h`, `en/health.h`, and XSK driver APIs. It uses generic mlx5e CQ, RQ, and XDPSQ open/close helpers and RX timestamp translation.

## Integration Points

`pool.c` calls these routines when a bound pool becomes active or inactive on an opened, XDP-enabled channel. Channel reopen logic also depends on this setup path when XSK pools were registered while the device was closed or before an XDP program existed.

## Risks

XSK queues must be separate from the normal XDPSQ so old UMEM completions cannot arrive after a pool is disabled and re-enabled. Activation must coordinate with ICOSQ recovery and NAPI using `synchronize_net()`. Validation has to reject configurations early; otherwise channel reopen could fail after the interface has already committed to new settings.

## Test/Build Signals

Build signals are successful linkage with generic mlx5e queue helpers. Runtime signals include XSK queue creation only when both a pool and XDP program are present, correct failure unwind when any CQ/RQ/SQ open fails, and no RX refill after deactivation.
