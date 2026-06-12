# Research: sources/linux/drivers/scsi/bnx2fc/bnx2fc_fcoe.c

## Purpose
`bnx2fc_fcoe.c` is the main driver integration file. It connects `bnx2fc` to libfcoe, libfc, the SCSI midlayer, FC transport sysfs, Broadcom CNIC, netdevices/VLANs, CPU hotplug, worker threads, firmware lifecycle, link events, FIP/FCoE receive/transmit, vports, and module load/unload.

## Important APIs/Data Structures
Important globals/templates:

- Driver/module metadata and module parameters: `bnx2fc_debug_level`, `bnx2fc_devloss_tmo`, `bnx2fc_max_luns`, `bnx2fc_queue_depth`, `bnx2fc_log_fka`.
- Global lists/locks: `adapter_list`, `if_list`, `adapter_count`, `bnx2fc_dev_lock`, `bnx2fc_global`, per-CPU `bnx2fc_percpu`, and `bnx2fc_wq`.
- Integration templates: `struct fcoe_transport bnx2fc_transport`, `struct fcoe_sysfs_function_template`, `struct fc_function_template` for physical and vport hosts, `struct scsi_host_template`, `struct libfc_function_template`, and `struct cnic_ulp_ops`.

Important functions include module entry/exit (`bnx2fc_mod_init()`, `bnx2fc_mod_exit()`), controller create/destroy/enable/disable paths, CNIC callbacks (`bnx2fc_ulp_init/exit/start/stop`, `bnx2fc_indicate_netevent`), firmware lifecycle (`bnx2fc_fw_init()`, `bnx2fc_fw_destroy()`), FCoE/FIP receive and transmit paths, lport/vport setup and teardown, SCSI host configuration, CPU hotplug worker creation, and statistics/sysfs helpers.

## Control Flow
Module init attaches an FCoE transport, initializes global lists/locks, attaches FC transport templates, creates a driver workqueue, starts a global L2 receive thread, initializes per-CPU fast-path work queues, registers CPU hotplug callbacks, and registers the CNIC ULP driver. CNIC init/start creates HBA state, binds PCI/net devices, allocates firmware/task resources, registers with CNIC, initializes firmware, and starts discovery when appropriate.

FCoE controller creation allocates an interface plus `fcoe_ctlr`, creates/configures an `fc_lport` and `fcoe_port`, registers packet handlers, configures libfc, and starts FIP discovery or fabric login. Enable/disable paths transition controller state, start or stop discovery, and coordinate link/firmware state. Destroy paths stop the port, unregister packet handlers, tear down lports/vports, release interfaces with krefs, and eventually destroy HBA state.

Receive flow queues FCoE/FIP skbs from packet handlers to either the global L2 thread or per-CPU fast-path worker context. Transmit flow chooses offloaded FCoE command submission when possible and sends non-offloaded FIP/FCoE frames through the netdevice. Module exit reverses registration order: drain adapter list, stop CNIC/HBAs, unregister CNIC, stop threads, remove CPU hotplug state, destroy the workqueue, release FC transport, and detach FCoE transport.

## Dependencies
This file depends on Linux module, netdevice, VLAN, kthread, CPU hotplug, workqueue, PCI, ethtool, and SCSI/FC transport infrastructure. It relies on libfc/libfcoe for lport, FIP, FCoE controller, exchange, and LESB operations. It relies on CNIC for firmware ULP registration, KWQE submission, KCQE callbacks, and link events. It calls local helpers declared in `bnx2fc.h` and implemented in `bnx2fc_hwi.c`, `bnx2fc_els.c`, `bnx2fc_io.c`, and `bnx2fc_tgt.c`.

## Integration Points
External integration points are broad:

- Kernel module loader through `module_init()`/`module_exit()`.
- FCoE sysfs/transport through `fcoe_transport_attach()` and controller operations.
- FC transport through host/vport function templates and `fc_attach_transport()`.
- SCSI midlayer through `bnx2fc_shost_template` callbacks such as queuecommand and error handling.
- libfc through `bnx2fc_libfc_fcn_templ`.
- CNIC through `bnx2fc_cnic_cb`.
- Network stack through packet handlers for FIP/FCoE and netdevice/VLAN state.
- CPU hotplug through per-CPU I/O threads.

## Risks
The main risks are ordering and lifetime issues across several subsystems. CNIC callbacks can race with netdevice/controller teardown, so global lock ordering and krefs matter. Module exit explicitly avoids calling CNIC unregister with `bnx2fc_dev_lock` held because of rtnl-lock ordering. Packet receive queues and per-CPU work must be drained before threads disappear. Firmware init/destroy waits must not leave adapter flags stuck. VLAN and physical-device binding must stay consistent or FCoE traffic can use the wrong netdev/MAC. Many runtime paths depend on functions outside this subset, so integration bugs may surface as SCSI timeouts or libfc state-machine failures.

## Test/Build Signals
Build signals include successful linking of the composite `bnx2fc` object with SCSI, libfc/libfcoe, and CNIC symbols. Runtime signals include module load/unload, `fcoe_transport` registration, CNIC ULP init/start callbacks, firmware init success, sysfs controller create/enable/disable/destroy, link event handling, FIP discovery, lport login, SCSI host registration, vport lifecycle, CPU hotplug thread creation/removal, and clean unload with drained queues.
