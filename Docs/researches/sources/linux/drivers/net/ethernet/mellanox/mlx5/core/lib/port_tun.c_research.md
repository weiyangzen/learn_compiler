# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/port_tun.c

## Purpose
This file manages firmware tunnel entropy calculation policy for mlx5 ports. It tracks whether tunnel types require entropy calculation enabled or disabled and programs PCMR port-check registers accordingly, with special handling for GRE versus VXLAN/L3 tunnels.

## Important APIs/Data Structures
Public functions are `mlx5_init_port_tun_entropy`, `mlx5_tun_entropy_refcount_inc`, and `mlx5_tun_entropy_refcount_dec`. Local `struct mlx5_port_tun_entropy_flags` captures capability and current state bits for force, generic entropy calculation, and GRE-specific entropy calculation. The public state is `struct mlx5_tun_entropy` from the header.

## Control Flow
Initialization records the device, initializes the lock, queries current PCMR flags, and sets software counters to zero. `mlx5_tun_entropy_refcount_inc` locks state and approves VXLAN/L3 tunnel entries only when entropy is currently enabled; for NVGRE it disables entropy on the first disabling entry and increments a disable refcount on success. Decrement reverses counts and re-enables entropy when the last GRE disabling entry is removed.

`mlx5_set_entropy` queries current hardware flags, prefers GRE-specific controls when available, otherwise uses global entropy calculation controls, handling forced state and rejecting conflicts with active enabling entries.

## Dependencies
The file depends on mlx5 port PCMR query/set helpers, mlx5 reformat type constants for VXLAN, L3 tunnel, and NVGRE, mutexes, and mlx5 logging.

## Integration Points
Flow steering or encapsulation code calls the refcount APIs around creation and destruction of tunnel reformat rules. Port firmware settings are updated so hardware entropy behavior matches the active tunnel rule mix.

## Risks
Mixed tunnel types can conflict: GRE may require disabling entropy while VXLAN/L3 users require it enabled, producing `-EOPNOTSUPP`. External firmware or applications can change PCMR settings; the code detects some unexpected forced states but cannot prevent all races outside the mutex. The decrement path only treats VXLAN as enabling, while increment accepts VXLAN and L3 tunnel, so L3 tunnel users must be checked for balanced accounting.

## Test/Build Signals
Tests should cover devices with no PCMR support, generic entropy support, GRE-specific support, force support, VXLAN/L3 success while enabled, GRE disable/re-enable on first/last entry, and mixed VXLAN plus GRE rejection. Build coverage requires port register helpers and reformat type constants.
