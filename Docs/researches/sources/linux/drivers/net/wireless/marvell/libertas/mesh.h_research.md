# Research: sources/linux/drivers/net/wireless/marvell/libertas/mesh.h

## Purpose
`mesh.h` declares the Libertas mesh interface used by the common core, TX/RX paths, and ethtool code. It also provides no-op stubs when mesh support is not compiled.

## Important APIs/data structures
When `CONFIG_LIBERTAS_MESH` is enabled, the header declares lifecycle APIs `lbs_init_mesh`, `lbs_start_mesh`, `lbs_deinit_mesh`, and `lbs_remove_mesh`; channel control through `lbs_mesh_set_channel`; TX/RX helpers `lbs_mesh_set_dev` and `lbs_mesh_set_txpd`; and ethtool helpers for stats count, strings, and values. `lbs_mesh_activated` is an inline check for `priv->mesh_tlv`.

## Control flow
No major executable flow exists beyond the inline activation test and stub macros. The stubs make callers in `main.c`, `rx.c`, and `tx.c` compile and behave as if no mesh device exists when mesh support is disabled.

## Dependencies
The enabled path includes `host.h` and `dev.h`, and forward-declares packet descriptors and command structures. It depends on `CONFIG_LIBERTAS_MESH` to select either real declarations or compile-time no-ops.

## Integration points
`main.c` uses the lifecycle APIs during card start/stop/removal. `rx.c` uses `lbs_mesh_set_dev` to select the target netdev for incoming frames. `tx.c` uses `lbs_mesh_set_txpd` before handing a frame to firmware. Ethtool integration uses the stats declarations when the mesh device is queried.

## Risks
The stub path must preserve signatures and return values expected by callers. Any mismatch between enabled and disabled variants can produce build failures or behavior differences. `lbs_mesh_activated` assumes `mesh_tlv` is the authoritative feature flag.

## Test/build signals
Build both with and without `CONFIG_LIBERTAS_MESH`. In the disabled build, no mesh sysfs/netdev behavior should be present and callers should still compile. In the enabled build, symbols must link against `mesh.c`.
