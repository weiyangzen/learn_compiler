# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/xsk/setup.h

## Purpose

This header declares the AF_XDP queue lifecycle functions for mlx5e channels. It lets pool management and channel setup code validate XSK receive parameters and open, close, activate, or deactivate the XSK queue pair.

## Important APIs/Data Structures

- `mlx5e_validate_xsk_param` checks XSK-specific receive geometry against mlx5e parameters and device capabilities.
- `mlx5e_open_xsk` and `mlx5e_close_xsk` manage the XSK RQ, XSK SQ, and their CQs for one channel.
- `mlx5e_activate_xsk` and `mlx5e_deactivate_xsk` toggle runtime queue readiness.
- The declarations use `struct mlx5e_params`, `struct mlx5e_rq_opt_param`, `struct mlx5e_channel_param`, `struct xsk_buff_pool`, and `struct mlx5e_channel`.

## Control Flow

Callers validate parameters before opening queues, open XSK resources during bind or channel reopen, activate them once steering can use them, and deactivate them before close or pool removal. The API keeps resource allocation separate from data-path enablement.

## Dependencies

The header depends on mlx5e core structures from `en.h` and forward-declares XSK parameter and channel parameter types. It indirectly relies on AF_XDP pool types used in the open function.

## Integration Points

`pool.c` is the primary consumer for live bind/unbind. Channel lifecycle code can use the same declarations to restore XSK queues when existing pool bindings become active after netdevice open or XDP program changes.

## Risks

Misordering open, activate, deactivate, and close can expose partially initialized queues to NAPI or leave queues enabled during teardown. Callers are responsible for holding the appropriate driver state lock around lifecycle transitions.

## Test/Build Signals

Compile coverage confirms type visibility across XSK setup and pool files. Runtime coverage should include live pool bind/unbind, device down/up with an existing pool, and XDP program attach after pool registration.
