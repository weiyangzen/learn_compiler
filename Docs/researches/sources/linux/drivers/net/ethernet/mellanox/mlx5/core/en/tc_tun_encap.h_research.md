# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc_tun_encap.h

## Purpose
Declares the tunnel encapsulation management API used by mlx5e TC flow offload code. It separates attach/detach of encap, decap, route tracking, destination setup, tunnel-info duplication, RX tunnel attribute extraction, and lifecycle management.

## Important APIs/Data Structures
The header exports `mlx5e_attach_encap` and `mlx5e_detach_encap` for per-destination tunnel encap objects, `mlx5e_attach_decap` and `mlx5e_detach_decap` for decap reformat objects, `mlx5e_attach_decap_route` and `mlx5e_detach_decap_route` for RX tunnel route tracking, and `mlx5e_tc_tun_encap_dests_set/unset` for all encapsulated destinations on a flow.

It also exports `mlx5e_dup_tun_info`, `mlx5e_tc_set_attr_rx_tun`, and lifecycle functions `mlx5e_tc_tun_init` and `mlx5e_tc_tun_cleanup`. The header includes `tc_priv.h`, so it relies on the private flow layout.

## Control Flow
TC flow setup calls destination set/attach helpers after parsing actions and tunnel info. Flow teardown calls unset/detach helpers to unlink flow references and release shared resources. During parser setup, RX tunnel attributes can be extracted from a flow spec before route tracking. Driver initialization creates the tunnel encap manager, and teardown unregisters it.

## Dependencies
Depends on `struct mlx5e_priv`, `struct mlx5e_tc_flow`, `struct mlx5_flow_attr`, netdevices, netlink extack, and `struct ip_tunnel_info`. The implementation uses eswitch offload locks and flow hardware rule helpers.

## Integration Points
Consumed by main TC offload code and implemented by `tc_tun_encap.c`. It bridges parsed tunnel actions from `tc_priv.h` to common tunnel logic in `tc_tun.c` and protocol-specific operation tables.

## Risks
The API requires consistent `out_index` ownership for multi-destination flows. Attach functions may partially initialize flow fields; detach functions must tolerate that. Callers must pair set/unset and attach/detach paths to avoid leaked reformat objects, route entries, or flow references.

## Test/Build Signals
Build failures surface when TC private flow structures or mlx5 flow attributes change. Runtime signals come from TC tunnel encap/decap add/delete tests, especially multi-destination flows, failed attach rollback, and cleanup after route or neighbor invalidation.
