# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/qos.h

## Purpose

`qos.h` declares the eswitch QoS interface used by the mlx5 eswitch core and devlink rate code when `CONFIG_MLX5_ESWITCH` is enabled. It does not implement scheduling itself; it exposes lifecycle, per-vport rate limiting, vport QoS-tree accessors, and devlink rate callbacks for leaf and node objects.

The header is intentionally narrow: callers can initialize and clean up the eswitch QoS domain, set or read vport min/max rates, disable and free vport QoS state, inspect the scheduling element index or parent scheduling node, and route devlink rate operations into the QoS implementation.

## Important APIs/Data Structures

- `mlx5_esw_qos_init()` and `mlx5_esw_qos_cleanup()` manage eswitch-level QoS setup and teardown.
- `mlx5_esw_qos_set_vport_rate()` and `mlx5_esw_qos_get_vport_rate()` expose legacy vport rate controls using max/min Mbps values.
- `mlx5_esw_qos_vport_disable()` and `mlx5_esw_qos_vport_qos_free()` tear down vport-specific QoS state.
- `mlx5_esw_qos_vport_get_sched_elem_ix()` returns the firmware scheduling element index associated with a vport.
- `mlx5_esw_qos_vport_get_parent()` exposes the vport QoS parent node, represented as `struct mlx5_esw_sched_node`.
- Devlink rate callbacks include leaf setters for `tx_share`, `tx_max`, and `tc_bw`, node setters for `tx_share`, `tx_max`, `tc_bw`, node create/delete, and parent setters for leaf and node relationships.

The main data structures are opaque in this header: `struct mlx5_eswitch`, `struct mlx5_vport`, `struct mlx5_esw_sched_node`, `struct devlink_rate`, and `struct netlink_ext_ack`. Their layout is supplied by other mlx5 and devlink headers.

## Control Flow

The header defines no executable control flow, but it establishes the expected call order:

1. Eswitch creation calls `mlx5_esw_qos_init()` before QoS users can manipulate vport rates or devlink rate objects.
2. Vport enable/configuration paths call rate or parent update APIs as policy changes arrive.
3. Vport disable and eswitch teardown paths call vport cleanup helpers before `mlx5_esw_qos_cleanup()`.
4. Devlink invokes the declared rate callbacks to translate user-visible rate tree operations into mlx5 scheduling tree changes.

## Dependencies

This interface depends on `CONFIG_MLX5_ESWITCH`; when that symbol is disabled, the header contributes no declarations. It depends on eswitch, vport, devlink, and netlink-extack types being declared before use. The APIs are consumed by the eswitch core and devlink-facing control paths in the mlx5 driver.

## Integration Points

The header integrates three control surfaces:

- Legacy SR-IOV style vport rate configuration through `mlx5_eswitch_set_vport_rate()` style callers.
- Devlink rate tree configuration through the devlink rate callbacks.
- Vport lifecycle cleanup through eswitch enable/disable paths that must detach scheduling state as vports disappear.

The QoS state also ties into `struct mlx5_vport` and `struct mlx5_eswitch` fields documented in `eswitch.h`, where vports carry scheduling-node pointers and the eswitch owns a QoS domain reference count and root TSAR index.

## Risks

- The API surface exposes pointers to scheduling nodes, so callers must obey the QoS implementation's locking rules even though this header does not document them.
- Devlink callbacks carry `u64` rates while legacy vport APIs use `u32` Mbps values, so implementations must carefully validate range and units.
- Parent/child QoS tree updates can race with vport disable or eswitch cleanup unless all callers coordinate through the QoS domain lock.
- Because declarations only exist under `CONFIG_MLX5_ESWITCH`, non-eswitch builds need separate stubs or must avoid these calls entirely.

## Test/Build Signals

Build coverage should include `CONFIG_MLX5_ESWITCH=y` to verify all declared symbols are implemented and linked. Runtime validation should exercise devlink rate leaf/node creation, parent changes, `tx_share`, `tx_max`, traffic-class bandwidth settings, and vport disable cleanup. Negative tests should cover unsupported hardware, out-of-range rates, invalid parent relationships, and eswitch teardown with QoS users active.
