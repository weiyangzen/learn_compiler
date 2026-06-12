# Research: sources/linux/drivers/scsi/be2iscsi/be_iscsi.c

## Purpose

`be_iscsi.c` implements the be2iscsi driver's SCSI transport and libiscsi-facing operations. It creates/destroys iSCSI sessions and connections, binds connections to firmware TCP endpoints, manages default network interfaces, gets/sets iSCSI and network parameters, starts offload, allocates firmware CIDs, opens/closes TCP offload endpoints, reports stats, and exposes sysfs attribute visibility.

## Important APIs/Data Structures

- Session/connection operations: `beiscsi_session_create()`, `beiscsi_session_destroy()`, `beiscsi_session_fail()`, `beiscsi_conn_create()`, `beiscsi_conn_bind()`, and `beiscsi_conn_start()`.
- Interface operations: `beiscsi_iface_create_default()`, `beiscsi_iface_destroy_default()`, `beiscsi_iface_set_param()`, and `beiscsi_iface_get_param()`.
- Endpoint operations: `beiscsi_ep_connect()`, `beiscsi_ep_poll()`, `beiscsi_ep_disconnect()`, `beiscsi_ep_get_param()`, and internal `beiscsi_open_conn()`/`beiscsi_conn_close()`.
- Parameter/stat helpers: `beiscsi_set_param()`, `beiscsi_get_host_param()`, `beiscsi_get_macaddr()`, `beiscsi_conn_get_stats()`, and `beiscsi_attr_is_visible()`.
- CID management is handled by `beiscsi_get_cid()`, `beiscsi_put_cid()`, and endpoint cleanup in `beiscsi_free_ep()`.

## Control Flow

Userspace transport actions enter through the iSCSI transport callbacks registered elsewhere. Endpoint connect validates the SCSI host, HBA online state, and link state, creates an `iscsi_endpoint`, initializes the be2iscsi endpoint, allocates a firmware CID, records it in `ep_array`, sends a management open-connection command, waits for MCC completion, and stores the returned firmware handle.

Session creation requires an endpoint, clamps `cmds_max` to adapter capacity, calls `iscsi_session_setup()`, and creates a DMA pool for BHS buffers. Connection creation allocates libiscsi connection private data, and bind links it to an endpoint, records doorbell offset from the WRB context, and installs the connection in `conn_table`. Starting a connection maps libiscsi session/connection parameters into firmware offload bitfields, calls `beiscsi_offload_connection()`, then starts the libiscsi connection.

Disconnect invalidates and uploads the firmware connection with retries, waits briefly for completions, flushes CQs by temporarily disabling IRQ polling, frees endpoint/CID state, clears connection table state, and destroys the open-iscsi endpoint.

## Dependencies

This file includes libiscsi, SCSI transport iSCSI, SCSI host/device/command, SCSI netlink, and netlink headers plus `be_iscsi.h`. It depends on `be_main.h` and `be_mgmt.h` through that header for HBA structures, logging, firmware management commands, completion processing, and offload helpers. It uses firmware command functions from `be_cmds.c` through management helpers and MCC completion waits.

## Integration Points

The primary integration is with the open-iscsi transport layer: sessions, connections, endpoints, iface objects, host parameters, and sysfs visibility. It also integrates tightly with firmware resources allocated by probe code: CID arrays, WRB contexts, endpoint/connection tables, default queues, and HBA state bits. Network configuration calls into management functions for interface handles, IP, gateway, DHCP/static mode, VLAN, and NIC MAC retrieval.

## Risks

- Endpoint, connection table, and CID array consistency is critical. Error paths must free CIDs and clear `ep_array`/`conn_table` exactly once.
- `beiscsi_conn_close()` frees the CID even if invalidate/upload fails, which is intentional but can risk firmware/client state divergence after close failures.
- Some visible source lines are duplicated, including a repeated `beiscsi_hba_is_online()` check in `beiscsi_get_host_param()`, suggesting generated or merge artifacts should be reviewed before functional changes.
- Interface set operations parse netlink attributes and may apply partial batches before an error.
- Parameter clamping silently lowers requested iSCSI burst/data lengths to adapter limits; userspace must read back effective values if exact limits matter.

## Test/Build Signals

Build signals include successful linkage against the transport callbacks and management/offload helpers from the other be2iscsi objects. Runtime signals include iface creation/destruction, DHCP/static/VLAN updates, endpoint open/poll/disconnect, session and connection create/bind/start/destroy, link-down session failure, stats reporting, and repeated login/logout cycles without CID leaks.
