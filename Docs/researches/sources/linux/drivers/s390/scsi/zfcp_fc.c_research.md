# Research: sources/linux/drivers/s390/scsi/zfcp_fc.c

## Purpose

`zfcp_fc.c` implements Fibre Channel service logic above FSF command submission. It handles FC events, well-known-address generic service ports, incoming ELS notifications, name-server queries, port scans, ADISC link tests, symbolic name updates, and BSG CT/ELS job execution.

## Important APIs and Data Structures

Public functions include `zfcp_fc_enqueue_event()`, `zfcp_fc_post_event()`, `zfcp_fc_scan_ports()`, `zfcp_fc_incoming_els()`, `zfcp_fc_port_did_lookup()`, `zfcp_fc_trigger_did_lookup()`, `zfcp_fc_plogi_evaluate()`, `zfcp_fc_test_link()`, `zfcp_fc_link_test_work()`, `zfcp_fc_wka_ports_force_offline()`, `zfcp_fc_gs_setup()`, `zfcp_fc_gs_destroy()`, `zfcp_fc_exec_bsg_job()`, `zfcp_fc_timeout_bsg_job()`, `zfcp_fc_sym_name_update()`, and port scan gating helpers.

Important structures come from `zfcp_fc.h`: `struct zfcp_fc_req`, `struct zfcp_fc_wka_port`, and `struct zfcp_fc_wka_ports`. This file also owns `zfcp_fc_req_cache` and module parameters controlling automatic port rescan and scan timing.

## Control Flow

Incoming ELS status reads are decoded as PLOGI, LOGO, or RSCN. PLOGI and LOGO trigger forced reopen for matching WWPNs. RSCN tests affected ports with ADISC, emits FC events, and schedules a port scan. GID_PN lookup opens the directory service WKA port, sends a CT request, updates `port->d_id`, and resumes ERP port open.

Port scans open the directory service WKA port, send GPN_FT, parse returned WWPN/D_ID entries, enqueue new ports, reopen them, wait for ERP, and unregister no-longer-reported no-escape ports. ADISC link tests send an ELS request to a known D_ID and either keep the port valid or trigger forced recovery. BSG jobs wrap user CT/ELS requests into `zfcp_fsf_ct_els` and complete through BSG callbacks.

## Dependencies

The file depends on Linux workqueues, delayed work, allocation, random backoff, UTS name data, BSG library APIs, SCSI FC transport APIs, libfc constants, and FSF CT/ELS send functions. It calls ERP for recovery, adapter/port lookup helpers for discovery, and debug/SAN tracing indirectly through FSF.

## Integration Points

FSF status read handling calls `zfcp_fc_incoming_els()`. ERP calls FC helpers for D_ID lookup, link tests, WKA offline handling, and post-adapter-open scans. SCSI transport receives FC host events through `fc_host_post_event()`. User-space BSG CT/ELS jobs enter through `zfcp_fc_exec_bsg_job()` and complete through FSF handlers.

## Risks

WKA port state is refcounted and protected by a mutex, while request completions wake wait queues; incorrect ordering can strand generic service ports online or offline. Port scan parsing must respect chained versus unchained response sizes. RSCN handling can race with port removal or D_ID changes. ADISC deliberately clears `port->d_id` before sending, so error paths must trigger a fresh lookup. BSG requests trust scatterlists and timeouts supplied by the block layer, making cleanup and completion exactly-once behavior important.

## Test and Build Signals

Build signals include successful compilation against FC ELS/GS/NS and BSG APIs. Runtime signals include WKA open/close transitions, successful GID_PN and GPN_FT name-server requests, new port discovery, stale port removal, ADISC link test recovery, posted RSCN/link events, symbolic name update in NPIV mode, and BSG CT/ELS command completion with correct reply lengths.
