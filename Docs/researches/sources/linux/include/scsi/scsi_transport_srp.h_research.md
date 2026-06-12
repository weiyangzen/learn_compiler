# Research: sources/linux/include/scsi/scsi_transport_srp.h

## Purpose
`scsi_transport_srp.h` defines the SCSI RDMA Protocol transport class remote-port model, reconnect/failfast timers, and transport callbacks for SRP initiator drivers.

## Important APIs/Data Structures
- `struct srp_rport_identifiers` carries a 16-byte port ID and role.
- `enum srp_rport_state` models running, blocked, fail-fast, and lost states.
- `struct srp_rport` embeds a device, port ID, role, LLDD private data, mutex, state, reconnect counters/work, fast-I/O-fail timeout, dev-loss timeout, and delayed work.
- `struct srp_function_template` configures sysfs state exposure, timeout defaults, blocked-command timer behavior, and callbacks for reconnect, I/O termination, and rport deletion.
- APIs attach/release transport, add/delete/get/put rports, parse/validate timeouts, reconnect, start/stop timers, remove hosts, and handle command timeout through `srp_timed_out()`.
- `srp_chkready()` maps rport state to SCSI result codes for queuecommand readiness.

## Control Flow
SRP initiator drivers add remote ports for discovered targets. On link or target disruption, transport state can move to blocked, start reconnect and fastfail/dev-loss timers, and eventually fail I/O fast or remove the rport. Queuecommand paths use `srp_chkready()` or timeout callbacks to decide whether I/O can continue.

## Dependencies
The header depends on Linux transport class, types, mutexes, workqueues, SCSI command status values, and SCSI host templates through included transport infrastructure.

## Integration Points
It integrates SRP low-level initiator drivers with SCSI transport sysfs, SCSI timeout handling, and remote-port lifetime management. Its readiness helper mirrors FC remote-port behavior.

## Risks
Timeout values must satisfy reconnect/fastfail/dev-loss ordering or recovery behavior becomes inconsistent. State transitions are protected by the rport mutex and delayed work lifetimes must be cancelled on deletion. Returning success for blocked ports can intentionally keep timers running, so drivers must understand the policy.

## Test/Build Signals
Build signals include SRP initiator drivers attaching the transport. Runtime signals include rport add/delete, timeout parsing, reconnect attempts, fastfail/dev-loss transitions, host removal, and `srp_timed_out()` decisions.
