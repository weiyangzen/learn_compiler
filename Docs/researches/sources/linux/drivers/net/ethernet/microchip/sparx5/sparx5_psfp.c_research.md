# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_psfp.c

## Purpose
Implements Per-Stream Filtering and Policing resource management and hardware programming. It allocates stream filters, stream gates, and flow meters, programs gate control lists and service policers, and maps ISDX values to PSFP resources.

## Important APIs/Data Structures
Public APIs include `sparx5_psfp_isdx_get_sf()`, `sparx5_psfp_isdx_get_fm()`, `sparx5_psfp_sf_get_sg()`, `sparx5_isdx_conf_set()`, `sparx5_psfp_sf_add/del()`, `sparx5_psfp_sg_add/del()`, `sparx5_psfp_fm_add/del()`, and `sparx5_psfp_init()`. Static pools are `sparx5_psfp_fm_pool`, `sparx5_psfp_sg_pool`, and `sparx5_psfp_sf_pool`.

## Control Flow
Add paths allocate from the relevant pool, skip reconfiguration when the reference count indicates an already-used shared gate or meter, program hardware registers, and return one-based IDs. Stream gate add computes a future base time via `sparx5_new_base_time()`, writes admin gate state and cumulative GCL intervals, then triggers config-change copy to operational state. Flow meter add selects an SDLB group by rate, configures the policer, and links the SDLB index into the group.

## Dependencies
Depends on register macros, `sparx5_pool_*()`, `sparx5_sdlb_*()`, `sparx5_policer_conf_set()`, and PTP-backed base-time calculation from QoS.

## Integration Points
`sparx5_tc_flower.c` allocates PSFP resources for TC `gate` and `police` actions, then installs VCAP ISDX actions. QoS initialization calls `sparx5_psfp_init()` to initialize SDLB groups and enable ISDX lookup.

## Risks
Pool IDs are one-based and hardware zero can mean disabled in some contexts, so ID conversions are easy to misuse. Gate programming requires a config-change completion poll; timeout only logs debug. Flow meter add can leak a pool reference if later SDLB setup fails without rollback.

## Test/Build Signals
Runtime signals are TC gate/police offload success, expected ISDX-to-SFID/FMID register mapping, shared gate/meter reference behavior, and deletion clearing mappings. Build coverage validates PSFP struct definitions and register field macros.
