# Research: sources/linux/drivers/s390/scsi/zfcp_dbf.c

## Purpose
This file implements zfcp debug feature tracing. It records HBA/FSF events, recovery events, SAN request and response payloads, SCSI command details, error handling events, and per-adapter debug feature registration.

## Important APIs/Data Structures
- Module parameters `dbfsize` and `dbflevel` control debug area size and trace level.
- `struct zfcp_dbf` owns debug areas and per-area spinlocks.
- HBA trace APIs include `zfcp_dbf_hba_fsf_res()`, `zfcp_dbf_hba_fsf_fces()`, `zfcp_dbf_hba_fsf_reqid()`, `zfcp_dbf_hba_fsf_uss()`, `zfcp_dbf_hba_bit_err()`, and `zfcp_dbf_hba_def_err()`.
- Recovery trace APIs include `zfcp_dbf_rec_trig()`, `zfcp_dbf_rec_trig_lock()`, `zfcp_dbf_rec_run_lvl()`, `zfcp_dbf_rec_run()`, and `zfcp_dbf_rec_run_wka()`.
- SAN and SCSI APIs include `zfcp_dbf_san_req()`, `zfcp_dbf_san_res()`, `zfcp_dbf_san_in_els()`, `zfcp_dbf_scsi_common()`, and `zfcp_dbf_scsi_eh()`.
- `zfcp_dbf_adapter_register()` and `zfcp_dbf_adapter_unregister()` allocate and release per-adapter debug areas.

## Control Flow
Payload tracing splits long data into multiple PAY records under `pay_lock`. HBA trace functions fill a reusable record buffer with FSF request IDs, commands, statuses, sequence numbers, handles, status qualifiers, unsolicited status data, bit-error payloads, or deferred-error buffers, then call `debug_event()` at the requested level. Recovery trace helpers populate common adapter/port/LUN state and either ready/running queue counts or ERP action state. SAN helpers capture a fixed part of CT/ELS payload in the SAN record and optionally dump capped payload data into PAY records; GPN_FT responses are capped after the last valid entry. SCSI helpers capture command/result/retry metadata and optional FCP response IU payloads.

Adapter registration allocates `struct zfcp_dbf`, initializes locks, registers `rec`, `hba`, `pay`, `san`, and `scsi` debug areas named from the adapter device, installs the hex/ascii view, sets levels, and stores the debug feature pointer on the adapter. Any registration failure unregisters already-created areas and frees the allocation.

## Dependencies
The file depends on Linux module, ctype, slab, scatterlist, SCSI, FC, and S/390 `debug.h` APIs. It depends on zfcp debug record definitions and zfcp adapter, FSF, FC, ERP, QDIO, and SCSI structures. It also relies on endian helpers, Fibre Channel CT/NS structures, and FCP response formats.

## Integration Points
Other zfcp subsystems call these trace APIs around FSF request completion, unsolicited status processing, recovery triggers/runs, name-server SAN traffic, ELS receipt, SCSI command completion, and SCSI error handling. Adapter allocation in `zfcp_aux.c` registers debug areas early enough for later subsystem setup to trace failures.

## Risks
Trace buffers are shared per adapter and protected by spinlocks; missing locking would corrupt records. Payload length calculations must avoid reading beyond QTCB, status-read, scatterlist, or FCP response buffers. Debug-level checks avoid unnecessary work but must not skip required error visibility. GPN_FT response capping walks scatterlist pages and could mis-cap if request/response format assumptions change. Registration failure cleanup must unregister every successfully registered debug area.

## Test/Build Signals
Build signals include successful compilation against zfcp debug record definitions and S/390 debug feature APIs. Runtime checks include creation of per-adapter debug areas, module parameter effects on size and level, trace records for FSF responses, unsolicited status, recovery actions, SAN CT/ELS payloads, SCSI command completions, and clean unregister on adapter teardown. Fault-injection around debug registration should return `-ENOMEM` and leave no partial debug areas attached.
