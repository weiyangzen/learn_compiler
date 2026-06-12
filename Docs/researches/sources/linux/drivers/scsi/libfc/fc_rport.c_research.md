# Research: sources/linux/drivers/scsi/libfc/fc_rport.c

## Purpose

`fc_rport.c` implements libfc remote-port management. It owns remote-port private allocation/lifetime, the rport login/logoff state machine, FC transport-class add/delete integration, incoming ELS handling for logged-in peers, PRLI provider negotiation, and rport event serialization.

## Important APIs/data structures

- `struct fc_rport_priv` is the private remote-port object managed by kref/RCU, listed on `lport->disc.rports`, protected by `rp_mutex`, and mirrored into transport `struct fc_rport` private data when ready.
- Rport states include INIT, FLOGI, PLOGI_WAIT, PLOGI, PRLI, RTV, READY, ADISC, and DELETE.
- `rport_event_queue` is an ordered workqueue used for READY/FAILED/LOGO/STOP callbacks and transport-class deletion, avoiding callback execution under rport locks.
- Exported APIs include `fc_rport_lookup()`, `fc_rport_create()`, `fc_rport_destroy()`, `fc_set_rport_loss_tmo()`, `fc_rport_login()`, `fc_rport_logoff()`, `fc_rport_recv_req()`, `fc_rport_flush_queue()`, and `fc_rport_terminate_io()`.
- FC-4 provider instances `fc_rport_fcp_init` and `fc_rport_t0_prov` participate in PRLI negotiation through `fc_active_prov[]`.

## Control flow

Remote ports are created under discovery locking with `fc_rport_create()`, initialized in INIT, and added to the discovery rport list except for the directory server. `fc_rport_login()` marks the rport started and sends FLOGI in point-to-multipoint mode or PLOGI otherwise. PLOGI responses populate WWPN/WWNN, max sequence count, max frame size, and move to PRLI. PRLI sends/receives FC-4 service parameters, determines FCP initiator/target roles and retry/confirmation capabilities, then moves to RTV. RTV updates timeout values if accepted, but unsupported RTV still leads to READY. READY queues work that creates or updates the FC transport `fc_rport`, copies libfc private state into `rport->dd_data`, and notifies lport and low-level callbacks.

Logoff resets exchanges for both directions, sends LOGO, enters DELETE, and queues STOP handling. Failure/delete work invokes provider PRLO callbacks if needed, resets exchanges, deletes the FC transport rport, and either restarts login for started ports within retry limits or removes the private rport from discovery. Retry work re-enters the current state until retry limits are exceeded, then state-specific error handling decides delete, LOGO, PLOGI retry, or READY.

Incoming requests route through `fc_rport_recv_req()`. FLOGI, PLOGI, and LOGO are handled even without established login. Other ELS requests require a suitable rport state and are dispatched to PRLI, PRLO, ADISC, RRQ, REC, RLS, or RTV handlers. Request handlers build LS_ACC/LS_RJT frames, may create rports for incoming PLOGI, and use provider tables to answer PRLI service pages.

## Dependencies

The file depends on libfc public lport/rport/discovery types, SCSI FC transport class helpers (`fc_remote_port_add()`, `fc_remote_port_delete()`), exchange reset/send hooks, ELS frame construction helpers from `fc_encode.h`, provider tables from `fc_libfc.h`, workqueues, RCU lists, krefs, mutexes, and unaligned access helpers.

## Integration points

Discovery and lport code create, login, logoff, and receive requests through this module. `fc_lport.c` relies on rport callbacks for DNS and FDMI server readiness. FCP I/O reads remote-port private fields for max frame size, REC/SRR flags, and timeout values. FC transport class owns the visible `struct fc_rport`, while this file synchronizes libfc state into its `dd_data`. Low-level drivers can receive `rport_event_callback` notifications.

## Risks

Lifetime management spans RCU lookup references, ELS outstanding references, retry-work references, event-work references, and transport rport ownership. Event ordering is subtle because `event` is overwritten while work may already be queued. Lock ordering must keep rport mutex below lport/discovery mutexes. PRLI provider negotiation touches global provider tables and role compatibility; bad flags can suppress PLOGI or expose unusable targets. Delete/restart logic must reset exchanges in both directions to prevent stale I/O after rport loss.

## Test/build signals

Build signals include successful ordered workqueue setup via `fc_setup_rport()` and resolution of FC transport class and provider symbols. Runtime signals include rport discovery progressing PLOGI/PRLI/RTV/READY, transport rport creation with correct WWPN/WWNN/roles/maxframe, ADISC validation on relogin, LOGO/STOP deleting transport rports, PRLI request/response negotiation with FCP roles, proper exchange termination on rport loss, and no kref/RCU lifetime warnings during retry and flush paths.
