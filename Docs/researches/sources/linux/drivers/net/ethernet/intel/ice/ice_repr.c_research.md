# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_repr.c

## Purpose

This file implements ice switchdev port representor network devices for VFs and SFs. It owns representor netdev creation, registration, removal, queue state, per-CPU slow-path statistics, traffic-control flower offload setup, devlink port binding, and VF/SF-specific open and stop behavior.

## Important APIs/Data Structures

- `struct ice_repr` is the core object consumed from `ice_repr.h`; this file allocates it, attaches it to a netdev private area, and fills VF or SF operation callbacks.
- `struct ice_repr_pcpu_stats` stores per-CPU Rx/Tx packet, byte, and drop counters guarded by `u64_stats_sync`.
- `ice_repr_vf_netdev_ops` and `ice_repr_sf_netdev_ops` provide netdev operations for representors, including open, stop, start_xmit, stats, tc setup, and offload stats.
- Public helpers include `ice_repr_create_vf`, `ice_repr_create_sf`, `ice_repr_destroy`, `ice_netdev_to_repr`, `ice_is_port_repr_netdev`, `ice_repr_inc_tx_stats`, `ice_repr_inc_rx_stats`, `ice_repr_get`, `ice_repr_start_tx_queues`, and `ice_repr_stop_tx_queues`.
- The static `ice_repr_block_cb_list` tracks flow block callbacks used by tc flower setup.

## Control Flow

- `ice_repr_create_vf` and `ice_repr_create_sf` call the shared `ice_repr_create` allocator, set the representor type, store the VF/SF pointer, populate operation callbacks, and copy the parent MAC address.
- `ice_repr_create` allocates `struct ice_repr`, allocates an Ethernet netdev with `struct ice_netdev_priv`, allocates per-CPU stats, stores `src_vsi`, assigns `id` from the source VSI number, and sets MTU/device bounds.
- VF add flow creates a devlink VF port, binds it to the netdev, registers the netdev, drops VF LLDP Tx, configures eswitch VSI state, installs representor virtchnl ops, and initializes devlink rate topology when allowed.
- SF add flow creates a devlink SF port, binds/registers the representor netdev, and exports rate topology when allowed.
- VF open/stop forces the backing VF link state up or down, notifies the VF through virtchnl, and starts or stops representor carrier and Tx queues. SF open/stop only toggles carrier and Tx queues.
- Stats flow has two layers: `ndo_get_stats64` pulls backing VSI hardware Ethernet stats, while offload CPU-hit stats aggregate per-CPU slow-path counters updated by representor Rx/Tx helpers.
- TC setup accepts `TC_SETUP_BLOCK`, installs a simple flow block callback, and supports `TC_SETUP_CLSFLOWER` replace/destroy through `ice_add_cls_flower` and `ice_del_cls_flower`.
- Removal is callback based: VF removal deconfigures eswitch state, restores LLDP Tx, unregisters netdev, destroys devlink port, and restores default virtchnl ops; SF removal unregisters and destroys the SF devlink port.

## Dependencies

- Local driver headers include `ice.h`, `ice_lib.h`, `ice_eswitch.h`, `devlink/devlink.h`, `devlink/port.h`, `ice_sriov.h`, `ice_tc_lib.h`, and `ice_dcb_lib.h`.
- Linux networking dependencies include `net_device`, `net_device_ops`, carrier/queue control, rtnl stats, per-CPU stats allocation, tc block offload, and flower classifier types.
- Devlink integration depends on ice helpers for VF/SF port creation/destruction and optional Tx topology export.
- SR-IOV and virtchnl integration depends on `struct ice_vf`, VF readiness checks, VF link-state notification, and VF operation switching.
- Eswitch integration depends on VSI configuration, port xmit, representor storage in the PF xarray, and source VSI hardware stats.

## Integration Points

- Switchdev mode uses representor netdevs as control and slow-path interfaces for VF and SF ports.
- `ice_eswitch_port_start_xmit` is shared as `ndo_start_xmit`, so representor Tx packets enter the eswitch datapath rather than normal PF transmit.
- TC flower offloads installed on representors are translated into ice classifier rules against `repr->src_vsi`.
- `ice_repr_get` retrieves representors from `pf->eswitch.reprs`, allowing other eswitch code to find a representor by VSI-derived ID.
- Devlink ports bind the representor netdev to user-visible VF/SF port objects and rate topology nodes.

## Risks

- `ice_repr_get_stats64` returns early when `repr->ops.ready(repr)` reports not ready, leaving the supplied stats unchanged. Callers must tolerate zero or stale snapshots during VF/SF transitions.
- VF open/stop forcibly changes VF link state and notifies the VF. Misuse outside representor lifecycle can produce unexpected guest link behavior.
- Error unwinds in `ice_repr_add_vf` must preserve ordering: LLDP pass/drop state, eswitch VSI configuration, netdev registration, devlink ports, and virtchnl ops need matching rollback.
- Per-CPU stats require `u64_stats_sync` for 32-bit safety. Adding counters without the sync pattern would risk torn reads.
- `ice_repr_block_cb_list` is global to this file; TC block registration changes must preserve callback lifetime and unregister semantics.
- Representor identity is tied to `src_vsi->vsi_num`. If xarray keys or VSI numbering semantics change, lookup and cleanup paths need review.

## Test/Build Signals

- Build signal: this file should compile only when the eswitch, devlink, SR-IOV, TC, and DCB helper declarations match the representor API.
- Creation signal: VF and SF representor creation should allocate netdev and per-CPU stats, create devlink ports, register netdevs, and expose `NETIF_F_HW_TC`.
- Lifecycle signal: `ip link set <repr> up/down` should toggle carrier/queues, and for VFs should also drive virtchnl link notifications.
- Stats signal: hardware stats from `ndo_get_stats64` and CPU-hit offload stats should increase on expected datapaths; Tx drops should increment when xmit returns a non-success status.
- TC signal: flower replace and destroy through the representor should call into ice classifier add/delete helpers and reject unsupported setup types with `-EOPNOTSUPP` or `-EINVAL`.
