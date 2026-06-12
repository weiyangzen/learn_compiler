# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/vxlan.h

## Purpose
This header declares the mlx5 VXLAN UDP-port management API and provides configuration stubs when VXLAN support is not built.

## Important APIs/Data Structures
It forward-declares `struct mlx5_vxlan` and `struct mlx5_vxlan_port`. `mlx5_vxlan_max_udp_ports` returns the hardware maximum, defaulting to four. `mlx5_vxlan_allowed` treats non-NULL, non-error pointers as usable. Under `CONFIG_VXLAN`, the real create/destroy/add/delete/lookup/reset functions are declared; otherwise inline stubs return `-EOPNOTSUPP`, false, or no-op.

## Control Flow
Callers create a VXLAN manager, check `mlx5_vxlan_allowed`, add and delete UDP ports as tunnel configuration changes, and destroy the manager during cleanup. Stub builds allow callers to compile while naturally disabling functionality.

## Dependencies
The header depends on mlx5 driver capability macros and the kernel `CONFIG_VXLAN` symbol.

## Integration Points
Core initialization stores a `struct mlx5_vxlan *` on the core device. Tunnel offload modules use the API to synchronize UDP port configuration with firmware.

## Risks
Error pointers are used to encode unsupported creation; callers must not dereference before `mlx5_vxlan_allowed`. The default max-port fallback of four should match firmware behavior for devices that do not report a value.

## Test/Build Signals
Build with and without `CONFIG_VXLAN`. Runtime tests should verify unsupported stubs and capability-based max-port handling.
