# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/port_tun.h

## Purpose
This header defines the mlx5 tunnel entropy state object and declares the API used by tunnel rule code to balance entropy-calculation requirements.

## Important APIs/Data Structures
`struct mlx5_tun_entropy` stores the device pointer, counts of entries that need entropy enabled or disabled, the current software enabled flag, and a mutex protecting those fields. Public functions initialize the object and increment/decrement refcounts by reformat type.

## Control Flow
Callers initialize one `mlx5_tun_entropy` per device/port context. When creating a tunnel reformat rule, they call `mlx5_tun_entropy_refcount_inc`; if it succeeds, they later call `mlx5_tun_entropy_refcount_dec` with the same reformat type during cleanup.

## Dependencies
The header depends on mlx5 driver definitions and kernel mutex support through included mlx5 headers.

## Integration Points
Tunnel encapsulation code uses this API to coordinate firmware port entropy settings with VXLAN, L3 tunnel, and NVGRE reformat rules.

## Risks
The API relies on balanced inc/dec calls. Unbalanced calls can leave firmware entropy calculation forced off or software counters underflowed.

## Test/Build Signals
Build with tunnel offload users. Runtime validation should pair successful rule creation/destruction and check final counters return to zero.
