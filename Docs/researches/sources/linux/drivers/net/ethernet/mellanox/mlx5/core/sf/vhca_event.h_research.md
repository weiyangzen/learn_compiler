# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/vhca_event.h

## Purpose
This header exposes VHCA event support and command helpers for SF-capable builds, with no-op stubs for builds without `CONFIG_MLX5_SF`.

## Important APIs/Data Structures
`struct mlx5_vhca_state_event` carries hardware function ID, software function ID, and new VHCA state. `mlx5_vhca_event_supported()` checks `MLX5_CAP_GEN_MAX(dev, vhca_state)`. Enabled builds declare capability programming, notifier initialization, event init/start/stop/cleanup, notifier register/unregister, software-ID modify, event arm, state query, work enqueue, and workqueue flush helpers.

## Control Flow
Runtime support is gated by capability through `mlx5_vhca_event_supported()`. Compile-time support is gated by `CONFIG_MLX5_SF`; disabled builds provide empty lifecycle stubs.

## Dependencies
It depends on mlx5 core device definitions, notifier blocks, work structs, and capability macros from including contexts.

## Integration Points
All SF manager, SF device, and SF hardware-table code uses this header for VHCA state events and command helpers. Main mlx5 setup calls capability and notifier initialization hooks.

## Risks
Only some functions have disabled-build stubs; consumers outside the guarded build must not call enabled-only command helpers. Capability support and compile-time support are separate, so code must check both via the available APIs and implementation guards.

## Test/Build Signals
Compile with and without `CONFIG_MLX5_SF`. Runtime validation comes from successful event init/start, notifier registration, event arming, and state query behavior.
