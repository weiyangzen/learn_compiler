# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/health.c

## Purpose
Provides mlx5e health-reporting helpers for devlink fmsg formatting, CQ/EQ diagnostics, channel recovery, SQ state recovery, and resource dump attachment.

## Important APIs/Data Structures
- `mlx5e_health_fmsg_named_obj_nest_start/end()` wrap named devlink fmsg objects.
- `mlx5e_health_cq_diag_fmsg()`, `_cq_common_diag_fmsg()`, and `_eq_diag_fmsg()` emit queue diagnostics.
- `mlx5e_health_sq_to_ready()`, `mlx5e_health_recover_channels()`, and `mlx5e_health_channel_eq_recover()` implement recovery steps.
- `mlx5e_health_rsc_fmsg_dump()` and `mlx5e_health_queue_dump()` attach binary resource dumps.

## Control Flow
Reporter creation/destruction delegates to TX/RX reporter modules. Recovery locks RTNL, netdev, and mlx5e state before reopening channels if the interface is opened. SQ recovery transitions error-to-reset-to-ready. Resource dump loops over `mlx5_rsc_dump_next()` chunks and appends binary data to a devlink fmsg.

## Dependencies
Depends on devlink health/fmsg APIs, mlx5 queue commands, EQ polling, resource dump diagnostics, netdev locks, and mlx5e reporter modules.

## Integration Points
Used by TX/RX health reporters and error paths that need common diagnostic formatting or recovery behavior.

## Risks
Recovery lock ordering must remain consistent with netdev/channel code. `mlx5_core_query_cq()` return is not checked in `mlx5e_health_cq_diag_fmsg()`, so failed queries may emit zeroed status. Resource dumps can be unsupported or large; fmsg binary output is chunked to 1024 bytes.

## Test/Build Signals
Build with devlink health and resource dump support. Runtime signals include health reporter creation, successful channel reopen recovery, EQ polling recovery, and devlink fmsg dumps containing queue/resource data.
