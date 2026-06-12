# Research: sources/linux/drivers/scsi/qla2xxx/qla_edif_bsg.h

## Purpose

`qla_edif_bsg.h` defines the user/kernel BSG vendor ABI for EDIF. It describes commands and packed request/reply payloads used by a user-space authentication application to register with the driver, exchange authentication ELS frames, install/delete Security Associations, read FC session information and statistics, consume doorbell events, and acknowledge asynchronous events.

## Important APIs/Data Structures

- `enum auth_els_sub_cmd` distinguishes `SEND_ELS`, `SEND_ELS_REPLY`, and `PULL_ELS`.
- `struct extra_auth_els`, `qla_bsg_auth_els_request`, and `qla_bsg_auth_els_reply` extend FC BSG ELS requests with EDIF exchange metadata and control flags.
- `struct app_id`, `app_start`, `app_stop`, and `app_start_reply` implement app registration and capability reporting.
- `struct app_pinfo_req`, `app_pinfo`, and `app_pinfo_reply` report remote port identity, type, online state, and auth state.
- `struct app_sinfo_req`, `app_sinfo`, and `app_stats_reply` report per-port rekey and byte counters.
- `struct qla_sa_update_frame` is the app-supplied SA update/delete request, including direction/invalidate/force-delete/GMAC/key-size flags, SPI, salt, key material, WWNs, and port ID.
- `QL_VND_SC_*` constants are the vendor subcommands dispatched by `qla_edif_app_mgmt()`.
- `struct edif_app_dbell`, `edif_sa_update_aen`, `auth_complete_cmd`, and `aen_complete_cmd` describe asynchronous doorbell event payloads and app acknowledgements.

## Control Flow

The ABI flow starts with `QL_VND_SC_APP_START`, which activates driver doorbells and authentication queues. The app reads events through `QL_VND_SC_READ_DBELL`; events may indicate authentication needed, ELS received, SA update completion, or session shutdown. For ELS authentication the app uses the auth ELS request/reply structs to pull or send payloads. For keying, it sends `QL_VND_SC_SA_UPDATE` with `qla_sa_update_frame`, then observes `edif_sa_update_aen`. The app reports authentication result via `QL_VND_SC_AUTH_OK` or `QL_VND_SC_AUTH_FAIL`, can query state/stats, and finally unregisters with `QL_VND_SC_APP_STOP`.

## Dependencies

The header depends on FC BSG core structs, `port_id_t`, WWN sizing, and the EDIF version constant. It is tightly coupled with `qla_edif.c`, which copies these payloads to and from scatter-gather BSG buffers and uses the command constants as dispatch keys.

## Integration Points

This is the external EDIF contract for user space. Any authentication daemon or test tool must match these packed layouts and command constants. Internally, `qla_edif.h` embeds `qla_sa_update_frame` in `edif_sa_ctl`, while `qla_edif.c` uses `auth_complete_cmd`, `aen_complete_cmd`, and doorbell structures to coordinate session state with discovery and firmware IOCB paths.

## Risks

Because the structures are packed ABI, reordering fields or changing sizes breaks compatibility. Mixed endian handling is visible in `app_pinfo_req.remote_pid`, so user-space and kernel builds must agree on byte layout. The SA frame carries key material and destructive flags such as invalidate and force-delete; validation mistakes can delete the wrong SA or install unusable keys. Flexible-array replies require callers to size BSG buffers correctly.

## Test/Build Signals

Build validation is primarily compile compatibility between this header, `qla_edif.h`, and `qla_edif.c`. Runtime validation requires an EDIF-capable adapter and app exercising every vendor command: app start/stop, FC info/stat queries, ELS pull/send/reply, SA update/delete in TX and RX directions, doorbell reads, and event acknowledgements.
