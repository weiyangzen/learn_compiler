# Research: sources/linux/drivers/scsi/qla2xxx/qla_edif.c

## Purpose

`qla_edif.c` implements the qla2xxx EDIF control plane and encrypted-I/O data path hooks. It connects a user-space authentication application to firmware authentication ELS handling, manages doorbell events, tracks Security Association database indexes, builds SA update/delete IOCBs, starts EDIF-enabled SCSI commands, and tears down per-session EDIF state.

## Important APIs/Data Structures

- BSG entry points: `qla_edif_app_mgmt()`, `qla_edif_process_els()`, and `qla24xx_sadb_update()`.
- App lifecycle helpers: `qla_edif_app_start()`, `qla_edif_app_stop()`, `qla_edif_app_authok()`, `qla_edif_app_authfail()`, `qla_edif_app_getfcinfo()`, `qla_edif_app_getstats()`, and `qla_edif_ack()`.
- PUREX and doorbell queues: `struct enode`, `struct edb_node`, `qla_enode_init/stop`, `qla_edb_init/stop`, `qla_edb_eventcreate()`, and pending BSG read handling in `qla_edif_dbell_bsg()`.
- SA tracking: `struct edif_sa_ctl`, per-port TX/RX SA lists, `struct edif_sa_index_entry` lists in hardware data, RX/TX freepool bitmaps, and delayed RX delete entries in `fcport->edif.edif_indx_list`.
- Firmware IOCB builders and completions: `qla24xx_sa_update_iocb()`, `qla24xx_sa_replace_iocb()`, `qla28xx_sa_update_iocb_entry()`, `qla24xx_issue_sa_replace_iocb()`, and `qla28xx_start_scsi_edif()`.
- Public cleanup hooks: `qla2x00_release_all_sadb()`, `qla_edif_list_del()`, `qla_edif_sadb_release()`, `qla_edif_sadb_build_free_pool()`, `qla_edif_sadb_release_free_pool()`, `qla_edif_sess_down()`, and `qla_edif_clear_appdata()`.

## Control Flow

App registration enters through `qla_edif_app_mgmt()` with `QL_VND_SC_APP_START`. The driver validates `EDIF_APP_ID` and version, marks the doorbell active, resets or deletes existing sessions, initializes per-port EDIF counters, and schedules relogin or adapter reset depending on topology. App stop clears PUREX and doorbell queues and schedules secure sessions for deletion.

Authentication ELS frames arrive from firmware as PUREX IOCBs in `qla24xx_auth_els()`. The handler rejects oversized, truncated, unsupported, or inactive-app frames; otherwise it copies the ELS payload into an `enode`, queues it for the matching host, and posts a `VND_CMD_AUTH_STATE_ELS_RCVD` doorbell. User space pulls that payload through `qla_edif_process_els()` with `PULL_ELS`, or sends ELS/replies through BSG-backed SRBs after `qla_parse_auth_els_ctl()` prepares pass-through arguments.

SA update requests enter through `qla24xx_sadb_update()`. The driver finds the `fc_port`, allocates or reuses an SA index by SPI and direction, creates an `edif_sa_ctl`, and starts an `SRB_SA_UPDATE` IOCB. RX deletes are special: normal RX rekey delete is delayed until read completions prove traffic is using the new SA index, or until a timer forces the delete. `qla28xx_sa_update_iocb_entry()` consumes firmware completions, updates per-port `rx_sa_set`/`tx_sa_set`, posts SA completion doorbells, releases indexes on delete or failed update, and may schedule session deletion on selected firmware errors.

Encrypted SCSI commands use `qla28xx_start_scsi_edif()`. It allocates an outstanding handle, DMA maps the SCSI SG list, reserves firmware IOCB/exchange resources, allocates an FCP command buffer, builds a Type 6 command with `CF_EN_EDIF`, populates DSDs and FCP_CMND contents, updates per-port EDIF byte counters, posts the ring index, and unwinds DMA/resources on queuing errors.

## Dependencies

The file depends on qla core host, hardware, queue, SRB, discovery, target, and mailbox infrastructure; FC BSG and SCSI midlayer APIs; DMA pools and scatter-gather mapping; timers, spinlocks, krefs, jiffies, and work queues; firmware ABI structures from `qla_fw.h` and `qla_edif.h`; and user-visible EDIF BSG layouts from `qla_edif_bsg.h`.

## Integration Points

`qla_gbl.h` exposes this file's public functions to discovery, interrupt/completion, BSG, target, and SCSI start paths. Firmware response processing calls `qla28xx_sa_update_iocb_entry()` and `qla24xx_auth_els()`. SCSI command submission selects `qla28xx_start_scsi_edif()` when EDIF protection is active. Session lifecycle code calls `qla_edif_sess_down()` and `qla_edif_clear_appdata()` so user space sees shutdown events and stale ELS/doorbell nodes are removed.

## Risks

The highest-risk areas are concurrency and lifetime management: doorbell and PUREX lists are protected by spinlocks but BSG jobs can remain pending across timer and event paths; SA delete timers race with completions and session teardown; and SA index freepool updates must stay consistent with per-port control lists and hardware SADB lists. Error paths in `qla28xx_start_scsi_edif()` must unmap DMA, release FCP buffers, and return firmware resources exactly once. User-space ABI payloads include key material and port identifiers, so insufficient validation can install/delete keys for the wrong session. The code has topology-specific behavior for N2N and NPIV host lookup that can affect relogin and ELS routing.

## Test/Build Signals

Compile signals include the qla2xxx driver with BSG, target/session, and QLA28xx EDIF support. Runtime validation needs an EDIF-capable adapter and authentication app: start/stop registration, secure login, ELS pull/send/reply, TX and RX SA update/delete including RX delayed delete, rekey under I/O, SA update failure paths, session-down acknowledgement, app death cleanup, and encrypted SCSI reads/writes with firmware completions. Useful diagnostics include EDIF debug logs, doorbell read behavior, per-port stats, and absence of leaked pending BSG jobs, timers, or SA indexes after teardown.
