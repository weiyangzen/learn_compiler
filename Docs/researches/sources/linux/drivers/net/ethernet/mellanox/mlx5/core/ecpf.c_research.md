# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/ecpf.c

## Purpose
Handles embedded CPU PF initialization and cleanup, including enabling/disabling the external host PF HCA and waiting for host PF/VF page reclamation.

## Important APIs/Data Structures
- `mlx5_read_embedded_cpu()` reads the embedded CPU bit from the device initialization segment.
- `mlx5_cmd_host_pf_enable_hca()` and `_disable_hca()` issue firmware commands for host PF HCA state.
- `mlx5_ec_init()` / `mlx5_ec_cleanup()` are the public lifecycle hooks.

## Control Flow
Init exits for non-ECPF devices. For ECPF devices, it enables the host PF unless the ECPF eswitch manager will administer it through eswitch setup. Cleanup mirrors that disable path, then waits for host PF and VF firmware pages to be reclaimed.

## Dependencies
Depends on mlx5 command execution, eswitch host PF helpers, core device role helpers, MMIO access to `dev->iseg`, and firmware page counters.

## Integration Points
Called from core mlx5 device lifecycle when embedded CPU support is relevant. Coordinates with eswitch manager mode so host PF enablement is not duplicated.

## Risks
Incorrect role detection can leave the host PF HCA disabled or double-managed. Cleanup waits can time out if external host resources are still outstanding, producing warnings during teardown.

## Test/Build Signals
Build with ECPF/eswitch support. Runtime signals include successful host PF enable/disable commands on ECPF systems and no page-reclaim timeout warnings at cleanup.
