# Research: sources/linux/drivers/infiniband/hw/hfi1/sysfs.c

## Purpose

This file defines HFI1 sysfs exposure for RDMA device, port, congestion-control, routing map, and SDMA-engine attributes. It provides per-port binary congestion tables/settings, per-port SC/SL/VL mapping attributes, per-device board and context attributes, a diagnostic reset control, temperature reporting, and per-SDMA-engine kobjects for CPU affinity and VL reporting.

## Important APIs/Data Structures

- `hfi1_get_pportdata_kobj()` maps an RDMA port sysfs kobject to `struct hfi1_pportdata`.
- `cc_table_bin_read()` and `cc_setting_bin_read()` expose RCU-protected congestion control state as binary attributes.
- `cc_prescan_show()` and `cc_prescan_store()` expose an admin read/write congestion-control prescan switch.
- Attribute wrappers `struct hfi1_sc2vl_attr`, `struct hfi1_sl2sc_attr`, and `struct hfi1_vl2mtu_attr` carry the SC, SL, or VL index for generated per-port attributes.
- Device attributes expose `hw_rev`, `board_id`, `boardversion`, `nctxts`, `nfreectxts`, `serial`, `chip_reset`, and `tempsense`.
- `struct sde_attribute`, `sde_show()`, `sde_store()`, and `sde_ktype` define custom sysfs operations for each `struct sdma_engine.kobj`.
- `hfi1_verbs_register_sysfs()` and `hfi1_verbs_unregister_sysfs()` create and destroy `sdma%d` kobjects and their files.
- Exported attribute groups are `ib_hfi1_attr_group` and `hfi1_attr_port_groups`.

## Control Flow

- RDMA port sysfs reads for congestion tables/settings resolve the port, compute the exposed structure size, clamp `pos/count`, take an RCU read lock, copy from the active `cc_state`, and return the number of bytes copied.
- `cc_prescan_store()` accepts buffers beginning with `on` or `off` and updates `ppd->cc_prescan`; unrecognized values are ignored while still returning `count`.
- SC-to-VL, SL-to-SC, and VL-to-MTU attributes are generated through macros, each show function using the embedded index to read the relevant device/port table.
- Device-level show functions convert the RDMA class device back to `struct hfi1_ibdev` and then `struct hfi1_devdata` to print board revision, board name/version, user context counts, serial number, and temperature data.
- `chip_reset_store()` requires the input to begin with `reset` and `dd->diag_client` to be set before calling `hfi1_reset_device()`.
- Per-SDMA sysfs registration loops over `dd->num_sdma`, initializes `dd->per_sdma[i].kobj` under the RDMA class device, and creates `cpu_list` and `vl` files.
- Per-SDMA stores require `CAP_SYS_ADMIN`; `cpu_list` delegates parsing and map mutation to SDMA code, while `vl` is read-only.
- Registration failure unwinds kobjects with `kobject_put()`, relying on kobject cleanup to remove files already created.

## Dependencies

- Kernel sysfs, kobject, capability, ctype, and RDMA sysfs helpers are used directly.
- Local headers `hfi.h`, `mad.h`, and `trace.h` provide device/port data, congestion state, reset, temperature, and SDMA helper declarations.
- Congestion-control structures include `struct cc_state`, `struct ib_cc_table_entry_shadow`, and `struct opa_congestion_setting_attr_shadow`.
- SDMA functions `sdma_get_cpu_to_sde_map()`, `sdma_set_cpu_to_sde_map()`, and `sdma_engine_get_vl()` are implemented in `sdma.c`.
- RDMA core macros such as `IB_PORT_ATTR_ADMIN_RW`, `BIN_ATTR_RO`, and `DEVICE_ATTR_*` provide the sysfs registration glue.

## Integration Points

- RDMA core consumes `ib_hfi1_attr_group` and `hfi1_attr_port_groups` when registering the HFI1 InfiniBand device and ports.
- User-space management tools read congestion-control binary files, SC/SL/VL maps, board identity, context availability, serial, and temperature through `/sys/class/infiniband/...`.
- Diagnostic tooling can write `reset` to `chip_reset` when a diagnostic client is active.
- Per-SDMA `cpu_list` sysfs files control the CPU-to-engine affinity map used by `sdma_select_user_engine()`.
- Per-SDMA `vl` reports the current VL assignment from the RCU SDMA map.

## Risks

- Binary congestion reads copy live RCU-protected state. The code handles missing `cc_state`, but readers can still observe a snapshot that changes between separate reads.
- `cc_prescan_store()` does not reject invalid strings; it silently leaves the previous value unchanged while returning success.
- The selected source's `port_sc2vl_attributes` lists attribute 24 twice, which would duplicate one sysfs file pointer and omit a distinct entry expectation for the table ordering.
- The selected source's `tempsense_show()` declares `struct hfi1_devdata *dd` twice in the same scope, which is a compile-time risk if this file is built as shown.
- Per-SDMA registration failure unwinds from the current index down to zero. This relies on `kobject_put()` being safe for partially initialized entries.
- `sde_store()` enforces `CAP_SYS_ADMIN`, but individual store handlers still need to validate input sizes, CPU masks, and mapping consistency.

## Test/Build Signals

- Build signal: this file should compile cleanly with RDMA sysfs macros and local HFI1 declarations; the duplicated `dd` declaration noted above is an immediate source-level build concern.
- Sysfs signal: registered devices should expose expected device attributes, port groups `CCMgtA`, `sc2vl`, `sl2sc`, `vl2mtu`, and per-engine `sdma%d/cpu_list` and `sdma%d/vl`.
- Permission signal: non-admin writes to SDMA `cpu_list` should fail with `-EPERM`, while admin writes should parse valid CPU lists.
- Congestion signal: binary reads should handle partial offsets/counts and return `-EINVAL` when congestion state is unavailable.
- Device signal: `chip_reset` should reject anything other than `reset` or missing diagnostic context, and `tempsense` should report seven numeric fields after a successful sensor read.
