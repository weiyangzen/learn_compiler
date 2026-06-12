# Research: sources/linux/include/linux/mlx5/eswitch.h

## Purpose
This header defines the public mlx5 embedded-switch interface used by representor drivers, switchdev/offloads code, and metadata-aware flow steering. It provides eswitch mode constants, representor state and callbacks, vport lookup helpers, metadata layout definitions for registers C0/C1, and disabled-build stubs for configurations without eswitch support.

## Important APIs/Data Structures
`MLX5_ESWITCH_MANAGER(mdev)` tests the firmware eswitch-manager capability. Eswitch mode values are `MLX5_ESWITCH_LEGACY` and `MLX5_ESWITCH_OFFLOADS`; representor types are `REP_ETH` and `REP_IB`; representor lifecycle states are unregistered, registered, and loaded.

`struct mlx5_eswitch_rep_ops` supplies representor callbacks for load, unload, protocol-device lookup, and switchdev pair/unpair events. `struct mlx5_eswitch_rep_data` stores per-type private data and atomic state. `struct mlx5_eswitch_rep` describes a vport representor with per-protocol data, vport number, VLAN metadata, optional IB `vport_index`, VLAN refcount, and parent eswitch pointer.

Public helpers register and unregister vport representors, locate protocol devices or representors by vport, get the uplink protocol device, and install send-to-vport flow rules. When `CONFIG_MLX5_ESWITCH` is enabled, the header also exposes encap-mode lookup, metadata capability predicates, eswitch mode/total-vport/core-device lookup, and vport metadata generation for match and set actions.

## Control Flow
Representor users register callback tables per representor type, then the eswitch core loads/unloads representors and routes switchdev pair/unpair events through those callbacks. Flow setup can obtain representor state, protocol devices, and metadata values before adding rules such as send-to-vport rules.

Metadata flow is explicitly encoded. Register C0 stores PF number, source vport bits, and user-data bits for source-port matching and object mapping. Register C1 stores reserved marker, tunnel ID, tunnel options, and zone ID; reserved encodings mark slow-table goto-vport and bridge ingress VLAN push cases. Inline mode helpers reduce control flow to legacy-versus-switchdev checks.

## Dependencies
The header depends on `linux/mlx5/driver.h`, `linux/mlx5/vport.h`, and `net/devlink.h`. It uses mlx5 core device capability helpers, `MLX5_VPORT_PF`, `MLX5_VPORT_ECPF`, `GENMASK()`, flow handle/table types from flow steering, devlink eswitch encap modes, atomics, and conditional compilation through `CONFIG_MLX5_ESWITCH`.

## Integration Points
This is the bridge between mlx5 core device state and representor protocol drivers. Ethernet and IB representor implementations use `mlx5_eswitch_register_vport_reps()` and the callback table. Flow steering code consumes register C0/C1 metadata masks and values when building match/action rules. Devlink eswitch mode and encap-mode controls integrate through `mlx5_eswitch_mode()` and `mlx5_eswitch_get_encap_mode()`. `driver.h` stores the eswitch pointer in `struct mlx5_priv`.

## Risks
Metadata bit allocation is shared with flow steering, tunnel restore, conntrack zone restoration, IPsec mapped IDs, and bridge offloads; changing masks or reserved values can break packet classification. Disabled-build stubs return legacy mode, no encapsulation, false capability predicates, zero metadata, and no core device, so callers must handle lack of eswitch support. Representor state is per type and atomic, but lifecycle ordering between registration, load, unload, and protocol-device lookup remains a common race risk.

## Test/Build Signals
Build with `CONFIG_MLX5_ESWITCH` enabled and disabled to validate real declarations and stubs. Runtime signals include correct devlink legacy/offloads mode reporting, successful representor registration and teardown for Ethernet and IB types, valid source-vport metadata matches, correct tunnel/zone restoration through C1 encodings, and no calls dereferencing disabled-build stub `NULL` core-device results.
