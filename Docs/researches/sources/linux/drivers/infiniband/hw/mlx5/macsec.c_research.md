# Research: sources/linux/drivers/infiniband/hw/mlx5/macsec.c

## Purpose

`macsec.c` integrates RoCE GID programming with MACsec offload. It tracks MACsec netdevices, RoCE GIDs associated with them, and the steering rules needed to bind RoCE traffic to MACsec security associations. It also handles ambiguous GID cases where a MACsec GID and a physical GID share the same IP address.

## Important APIs and Data Structures

- `struct mlx5_reserved_gids` records a MACsec GID index and the corresponding physical GID attribute when an ambiguous IP is found.
- `struct mlx5_roce_gids` stores a saved RoCE GID index and IPv4 or IPv6 socket address for later SA rule replay.
- `struct mlx5_macsec_device` tracks one MACsec netdevice, its saved RoCE GIDs, TX rules, and RX rules.
- `mlx5r_macsec_init_gids_and_devlist()` allocates per-port reserved GID arrays and initializes the MACsec device list and mutex.
- `mlx5r_add_gid_macsec_operations()` and `mlx5r_del_gid_macsec_operations()` are called from RoCE GID add/delete paths in `main.c`.
- `mlx5r_macsec_event_register()` and `mlx5r_macsec_event_unregister()` attach to the mlx5 MACsec blocking notifier chain.

## Control Flow

Initialization first checks `mlx5_is_macsec_roce_supported()`. If supported, each port gets a `reserved_gids` array sized by the RoCE address table, with `macsec_index` initialized to `-1`. Adding a RoCE UDP-encap GID checks that the GID netdevice is a MACsec device with offload enabled. It then finds or creates a `mlx5_macsec_device`, checks for a physical GID with the same address through `rdma_find_gid()`, and if found, clears the physical GID from hardware while remembering the mapping. It programs MACsec RoCE steering rules and saves the GID address for future SA events.

Deletion reverses the operation. If the deleted GID was only a reserved physical GID marker, it drops the held GID attribute. Otherwise it finds matching ambiguous physical GID entries, restores their hardware RoCE address, removes MACsec steering rules, deletes the saved RoCE GID, and frees the MACsec device entry if all lists are empty.

MACsec SA add/delete events are serialized by `dev->macsec.lock`. SA add replays saved RoCE GIDs into TX/RX SA rules; SA delete removes matching rules by flow-steering ID and direction.

## Dependencies

The file includes `macsec.h` and `<linux/mlx5/macsec.h>`. It relies on RDMA GID cache helpers from headers included by `macsec.h`, on `set_roce_addr()` from `main.c`, and on mlx5 MACsec helper APIs such as `mlx5_macsec_add_roce_rule()`, `mlx5_macsec_del_roce_rule()`, `mlx5_macsec_add_roce_sa_rules()`, and `mlx5_macsec_del_roce_sa_rules()`.

## Integration Points

`main.c` calls `mlx5r_macsec_init_gids_and_devlist()` during the INIT stage and `mlx5r_macsec_dealloc_gids()` during cleanup. It calls `mlx5r_add_gid_macsec_operations()` before programming a normal RoCE GID and `mlx5r_del_gid_macsec_operations()` after clearing one. Device notifier stage registration in `main.c` calls the MACsec event register/unregister helpers.

## Risks

All list manipulation is protected by `dev->macsec.lock`, but netdevice references are acquired under RCU and must be paired with `dev_put()`. `get_macsec_device()` creates a device entry even on delete paths, so unexpected delete events can allocate state that must then be cleaned by `cleanup_macsec_device()`. Ambiguous GID handling depends on correct `rdma_put_gid_attr()` pairing and on restoring the physical GID when the MACsec GID is removed. Build-disabled behavior is provided by `macsec.h`; callers must not assume MACsec state exists without `CONFIG_MLX5_MACSEC`.

## Test and Build Signals

Build coverage should include `CONFIG_MLX5_MACSEC=y` and disabled configurations. Runtime signals include successful reserved GID allocation, adding a RoCEv2 GID on an offloaded MACsec netdevice, rule creation for existing and later-added SAs, cleanup on SA delete, and restoration of ambiguous physical GIDs. Negative tests should cover unsupported capabilities, non-MACsec netdevices, non-offloaded MACsec netdevices, allocation failures, and rule programming failure rollback.
