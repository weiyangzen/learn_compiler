# Research: sources/linux/drivers/scsi/libfc/fc_disc.c

## Purpose
Implements libfc remote-port discovery using Fibre Channel name-server queries and Registered State Change Notification handling.

## Important APIs/Data Structures
Exports `fc_disc_config` and `fc_disc_init`. Important internal routines include `fc_disc_start`, `fc_disc_restart`, `fc_disc_gpn_ft_req`, `fc_disc_gpn_ft_resp`, `fc_disc_gpn_ft_parse`, `fc_disc_single`, and `fc_disc_recv_rscn_req`. It operates on `struct fc_disc`, `struct fc_lport`, `struct fc_rport_priv`, and temporary `struct fc_disc_port` entries.

## Control Flow
Discovery starts by storing a completion callback, advancing `disc_id`, and sending a GPN_FT CT request for FCP ports. Responses may span multiple frames; parsing handles partial name records, creates or marks remote ports with the current `disc_id`, and completes on the last record. Completion logs in newly discovered ports and logs off stale ones. RSCN handling validates payloads, accepts valid notifications, performs GPN_ID for port-scoped changes, or restarts full discovery for broader changes or errors.

## Dependencies
Depends on libfc local-port and remote-port APIs, ELS/CT send operations, Fibre Channel name-server structures, delayed work, mutexes, krefs, and frame allocation/freeing helpers.

## Integration Points
`fc_disc_config` fills the local port transport template with discovery callbacks used by lport state management. RSCN requests enter through `disc_recv_req`, and discovered ports integrate with libfc rport login/logoff handling.

## Risks
Discovery locking forbids holding `disc_mutex` while acquiring lport locks. Multi-frame GPN_FT parsing is sensitive to sequence counts and partial-record buffering. RSCN fallback to full rediscovery is conservative but can cause repeated discovery under allocation failures or unstable fabrics.

## Test/Build Signals
Build with `CONFIG_LIBFC`. Test successful GPN_FT discovery, rejected name-server responses, FT-not-registered success handling, multi-frame and partial-record responses, RSCN port/area/domain/fabric formats, retry exhaustion, stop/final-stop behavior, and rport login/logoff transitions.
