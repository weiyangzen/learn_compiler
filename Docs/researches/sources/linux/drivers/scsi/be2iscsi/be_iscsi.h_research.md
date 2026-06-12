# Research: sources/linux/drivers/scsi/be2iscsi/be_iscsi.h

## Purpose

`be_iscsi.h` declares the be2iscsi transport-facing API implemented in `be_iscsi.c`. It connects the rest of the driver to open-iscsi operations for interface management, session/connection lifecycle, endpoint handling, parameter access, offload start, MAC retrieval, and stats.

## Important APIs/Data Structures

- Interface prototypes: `beiscsi_iface_create_default()`, `beiscsi_iface_destroy_default()`, `beiscsi_iface_get_param()`, `beiscsi_iface_set_param()`, and `beiscsi_attr_is_visible()`.
- Offload prototypes: `beiscsi_offload_connection()` and `beiscsi_offload_iscsi()`.
- Session and connection prototypes: `beiscsi_session_create()`, `beiscsi_session_destroy()`, `beiscsi_session_fail()`, `beiscsi_conn_create()`, `beiscsi_conn_bind()`, `beiscsi_set_param()`, and `beiscsi_conn_start()`.
- Endpoint and host prototypes: `beiscsi_ep_connect()`, `beiscsi_ep_poll()`, `beiscsi_ep_disconnect()`, `beiscsi_ep_get_param()`, `beiscsi_get_host_param()`, `beiscsi_get_macaddr()`, and `beiscsi_conn_get_stats()`.

## Control Flow

This header does not implement flow, but it exposes the callback surface used by transport registration and other driver modules. Typical flow starts with endpoint creation, then session creation, connection creation/bind, parameter setup, connection start/offload, stats/param queries during operation, and endpoint/session teardown. Interface helpers can be called independently for default iface creation or sysfs/netlink configuration.

## Dependencies

The header includes `be_main.h` and `be_mgmt.h`, which provide driver-private HBA, connection, endpoint, management, and offload types. Its declarations also require SCSI and iSCSI transport types such as `struct Scsi_Host`, `struct iscsi_iface`, `struct iscsi_endpoint`, `struct iscsi_cls_session`, `struct iscsi_cls_conn`, `enum iscsi_param`, and `struct iscsi_stats`.

## Integration Points

The declarations are consumed by the transport-registration code in the be2iscsi driver and by command/event code that needs to fail sessions or start offload work. `be_cmds.c` calls `beiscsi_session_fail()` on link-down async events. The offload declarations connect higher-level libiscsi connection state to hardware-specific offload setup implemented outside this file.

## Risks

- This header includes broad internal headers, so small type changes in management or main driver structures can force rebuilds across the transport layer.
- The API assumes the caller understands HBA online/link state and endpoint/session lifetime constraints; most safety checks live in `be_iscsi.c`.
- Some functions are transport callbacks with externally dictated signatures, so error reporting is constrained by open-iscsi expectations.

## Test/Build Signals

Build signals are clean prototype matching between this header, `be_iscsi.c`, and transport registration code. Runtime signals are successful callback registration, sysfs/netlink parameter access, login/logout flows, endpoint disconnect cleanup, and link-down session failure through the declared session helper.
