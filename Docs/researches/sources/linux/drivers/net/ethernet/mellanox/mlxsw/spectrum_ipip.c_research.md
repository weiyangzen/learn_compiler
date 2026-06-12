# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_ipip.c

## Purpose
This file implements Spectrum IP-in-IP/GRE tunnel offload operations for IPv4 GRE and IPv6 GRE. It extracts tunnel parameters from Linux tunnel netdevices, validates offloadability, programs encapsulation nexthops and decapsulation registers, reacts to tunnel netdevice changes, manages IPv6 destination KVDL references, initializes tunnel ECN tables, and resolves underlay devices.

## Important APIs/Data Structures
- Exported helpers include `mlxsw_sp_ipip_netdev_parms4()`, `mlxsw_sp_ipip_netdev_parms6()`, `mlxsw_sp_ipip_netdev_saddr()`, `mlxsw_sp_l3addr_is_zero()`, ECN init helpers, and `mlxsw_sp_ipip_netdev_ul_dev_get()`.
- `struct mlxsw_sp_ipip_ops` instances define generation/type-specific behavior. Arrays `mlxsw_sp1_ipip_ops_arr` and `mlxsw_sp2_ipip_ops_arr` select GRE4/GRE6 operations.
- `struct mlxsw_sp_ipip_parms` captures normalized local/remote address, link, and GRE input/output keys.
- `struct mlxsw_sp_ipip_entry` supplies overlay netdevice, overlay loopback RIF, cached parms, decap state, and IPv6 DIP KVDL index.

## Control Flow
GRE4 and GRE6 follow the same high-level pattern. The `parms_init` callback reads Linux tunnel private data and normalizes it into `mlxsw_sp_ipip_parms`. The `can_offload` callback permits only keyed/unkeyed GRE with inherited TTL/TOS or traffic class and complete local/remote addresses.

Nexthop updates program RATR IPIP entries. GRE4 packs the remote IPv4 address directly; GRE6 stores the remote IPv6 address in KVDL and packs the KVDL pointer. Decap configuration programs RTDP with the overlay loopback RIF, underlay RIF, SIP filtering, GRE key checks, and key value.

Netdevice change handling compares new and old parameters. Local address, output key, or link changes require tunnel updates; remote address changes update nexthops; input key changes update decap. GRE6 wraps this with KVDL get/put for the new and old remote IPv6 addresses.

ECN init writes all supported inner/outer ECN combinations to TIEEM/TIDEM registers for encapsulation and decapsulation.

## Dependencies
The file depends on Linux `ip_tunnel`, `ip6_tnl`, IP tunnel flags, ECN helpers, and mlxsw register packers for RATR, RTDP, TIEEM, and TIDEM. It also calls router/IPIP helpers such as loopback RIF accessors, tunnel promote/demote/update functions, IPv6 address KVDL reference helpers, and parsing depth behavior selected by ops fields.

## Integration Points
- Router tunnel management consumes `mlxsw_sp_ipip_ops` to create/update/demote IPIP entries.
- IPv6 GRE integrates with global IPv6 address-to-KVDL storage via `mlxsw_sp_ipv6_addr_kvdl_index_get()` and `mlxsw_sp_ipv6_addr_put()`.
- Underlay device lookup is exposed for overlay-to-underlay binding.
- ECN tables are shared tunnel hardware initialization needed before offloaded tunnel traffic is used.

## Risks
- Incomplete tunnels with zero local or remote address are valid in Linux but deliberately not offloaded here; relaxing this requires NBMA/LWT semantics.
- GRE4 and GRE6 differ in address storage: GRE6 must balance every KVDL get with a put across normal changes and rollback paths.
- `mlxsw_sp_ipip_ol_netdev_change_gre()` updates hardware before assigning cached parms; error paths must preserve old software state.
- Spectrum-1 GRE6 sets `double_rif_entry`, while Spectrum-2 does not; generation-specific behavior must remain aligned with hardware.
- ECN decap can trap invalid transitions, so table programming failures affect tunnel correctness globally.

## Test/Build Signals
- Build should validate compatibility with Linux tunnel parameter structures and mlxsw register APIs.
- Functional tests should cover GRE4/GRE6 offload acceptance/rejection, local/remote/key/link changes, nexthop updates, decap filtering, IPv6 KVDL cleanup, and ECN trap behavior.
- Error injection around KVDL allocation and register writes is valuable because rollback paths are nontrivial.
