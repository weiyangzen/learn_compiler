# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_nve.h

## Purpose
This header defines the common NVE state and operations interface. It lets shared NVE code manage global tunnel state while delegating NVE-type-specific validation, configuration, initialization, FDB replay, and offload cleanup to ops implementations such as VXLAN.

## Important APIs/Data Structures
- `struct mlxsw_sp_nve_config` is the normalized tunnel configuration: type, TTL, learning flag, UDP destination port, flow label, underlay table/protocol/source IP.
- `struct mlxsw_sp_nve` is the runtime NVE object containing config, multicast flood lists, IPv6 mapping state, parent Spectrum pointer, ops array, active tunnel count, multicast resource capacities, tunnel index, and underlay RIF index.
- `struct mlxsw_sp_nve_ops` defines `can_offload`, `nve_config`, `init`, `fini`, `fdb_replay`, and `fdb_clear_offload`.
- Extern ops: `mlxsw_sp1_nve_vxlan_ops` and `mlxsw_sp2_nve_vxlan_ops`.

## Control Flow
The common NVE code indexes an ops array by NVE type, asks the selected ops to validate user parameters, asks it to fill `mlxsw_sp_nve_config`, and calls its init/fini and FDB callbacks during FID enable/disable. The ops structure is also where generation-specific VXLAN differences are hidden from common code.

## Dependencies
The header depends on Linux netlink/rhashtable types and `spectrum.h` for core Spectrum, FID, NVE parameter, L3 protocol, and address definitions.

## Integration Points
- `spectrum_nve.c` owns `struct mlxsw_sp_nve` and invokes `struct mlxsw_sp_nve_ops`.
- `spectrum_nve_vxlan.c` implements the declared VXLAN ops.
- FID and switchdev code pass NVE params and rely on the common config stored here.

## Risks
- The config struct is compared with `memcmp()` in common code, so all fields must be fully initialized before comparison.
- `num_nve_tunnels` is RTNL-protected by convention; misuse outside that lock can allow conflicting shared tunnel state.
- Adding a new NVE type requires updating ops arrays and ensuring all config fields participate correctly in conflict detection.

## Test/Build Signals
- Build should validate VXLAN ops definitions against this interface.
- Tests should compare config normalization across devices and verify that only identical configs share the single hardware NVE tunnel.
