# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_ipip.h

## Purpose
This header defines the IPIP tunnel offload interface used by Spectrum router code and implemented by `spectrum_ipip.c`. It exposes helpers for reading tunnel netdevice parameters and declares the per-tunnel-type operation table used to abstract GRE4/GRE6 and ASIC-generation differences.

## Important APIs/Data Structures
- Parameter helpers: `mlxsw_sp_ipip_netdev_parms4()`, `mlxsw_sp_ipip_netdev_parms6()`, and `mlxsw_sp_ipip_netdev_saddr()`.
- Address helper: `mlxsw_sp_l3addr_is_zero()`.
- `enum mlxsw_sp_ipip_type` currently distinguishes GRE4 and GRE6.
- `struct mlxsw_sp_ipip_parms` is the normalized tunnel identity: underlay protocol, local and remote addresses, output link, input key, and output key.
- `struct mlxsw_sp_ipip_entry` tracks an offloaded overlay tunnel, including overlay netdev, loopback RIF, decap FIB entry, cached parameters, list node, and IPv6 DIP KVDL index.
- `struct mlxsw_sp_ipip_ops` is the main virtual interface: parameter initialization, nexthop update, offload validation, overlay loopback config, decap config, overlay netdevice change handling, and remote address reference management.

## Control Flow
Users select an ops table from `mlxsw_sp1_ipip_ops_arr` or `mlxsw_sp2_ipip_ops_arr` by `enum mlxsw_sp_ipip_type`. Router code can then validate a tunnel with `can_offload`, initialize cached parameters, create an overlay loopback using `ol_loopback_config`, program decap with `decap_config`, update nexthops through `nexthop_update`, and respond to netdevice changes through `ol_netdev_change`.

## Dependencies
The header includes Spectrum router definitions, Linux IPv4 FIB tunnel support, generic tunnel flags, and IPv6 tunnel definitions. It references `struct mlxsw_sp`, `struct mlxsw_sp_fib_entry`, `struct mlxsw_sp_rif_ipip_lb`, and register-facing tunnel configuration types declared in surrounding mlxsw headers.

## Integration Points
- Router code owns `struct mlxsw_sp_ipip_entry` instances and relies on this interface to keep hardware tunnel state synchronized with Linux tunnel devices.
- IPv6 address storage is integrated through `dip_kvdl_index` and the remote address set/unset callbacks.
- Generation-specific arrays let the main Spectrum driver choose different behavior for Spectrum-1 and Spectrum-2.

## Risks
- Callback contracts are stateful. For example, `rem_ip_addr_set()` must run before users consume `dip_kvdl_index`, and `rem_ip_addr_unset()` must be paired.
- The ops table mixes capability flags (`inc_parsing_depth`, `double_rif_entry`) with programming callbacks, so adding a new tunnel type requires complete initialization.
- The cached `parms` field is used for change detection; stale values can cause missed hardware updates.

## Test/Build Signals
- Header build coverage should catch signature drift between router users and implementation callbacks.
- Tests should exercise both ops arrays, GRE4/GRE6 parameter extraction, and netdevice change paths that depend on cached `mlxsw_sp_ipip_parms`.
