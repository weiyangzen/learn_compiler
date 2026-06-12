# Research: sources/linux/drivers/scsi/qla2xxx/qla_edif.h

## Purpose

`qla_edif.h` defines internal EDIF support types for qla2xxx. EDIF is the driver security path used by QLA28xx-class adapters to coordinate Fibre Channel authentication, Security Association updates, protected I/O flags, PUREX ELS delivery, and doorbell events to a user-space authentication application.

## Important APIs/Data Structures

- `EDIF_APP_ID` and `EDIF_MAX_INDEX` identify the supported application ABI and SA index capacity.
- `struct edif_sa_ctl` tracks one Security Association update/delete request, including SA index, delete index, firmware slot, state bits, owning `fc_port`, attached BSG job, and a copied `qla_sa_update_frame`.
- `struct pur_core`, `struct enode`, `struct purexevent`, and `struct pur_ninfo` model queued PUREX authentication ELS payloads waiting for user-space retrieval.
- `struct edif_dbell` models the doorbell event queue and an optional pending BSG read job.
- `struct sa_update_28xx` is the firmware IOCB layout for EDIF SA update/delete commands, including N_PORT handle, port ID, flags, key material, salt, SPI, control mode, and SA indexes.
- Macros such as `DBELL_ACTIVE`, `EDIF_SESSION_DOWN`, `EDIF_NEGOTIATION_PENDING`, `EDIF_SESS_DELETE`, and `EDIF_CAP` centralize feature/state predicates.

## Control Flow

This header does not implement full flows, but it encodes the state model consumed by `qla_edif.c`: user-space starts the app and activates `edif_dbell`; firmware PUREX ELS frames are stored as `enode` records; doorbell nodes notify the app; the app performs SA updates through `edif_sa_ctl` and `sa_update_28xx`; protected SCSI commands use EDIF flags once both TX and RX SAs are established.

## Dependencies

The header depends on qla core types such as `fc_port`, `scsi_qla_host_t`, `port_id_t`, BSG jobs, list heads, spinlocks, and EDIF BSG ABI structures, especially `struct qla_sa_update_frame` and ELS payload sizing. It also depends on qla discovery states and hardware predicates defined elsewhere.

## Integration Points

`qla_edif.c` is the primary consumer. `qla_fw.h` integrates EDIF at the firmware ABI layer through `cmd_type_6` control flags and status fields. Other qla modules use the predicates and public prototypes in `qla_gbl.h` to clear per-session app data, process SA completions, and gate encrypted I/O.

## Risks

The structs mirror firmware and user-visible expectations; field size, packing, and endian changes can break ABI. Several macros combine initiator mode, discovery state, and app state; changing them can alter login/logout behavior during authentication. SA indexes are split into RX/TX ranges and reused through bitmaps, so mismatched index constants can cause key leaks or firmware rejects.

## Test/Build Signals

Build validation requires qla2xxx with EDIF code enabled on QLA28xx-capable configurations. Runtime signals include successful app start/stop, PUREX delivery, SA update completion events, secure PRLI progression, and SCSI I/O using `CF_EN_EDIF` without firmware completion errors.
