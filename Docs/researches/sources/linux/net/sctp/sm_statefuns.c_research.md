# Research: sources/linux/net/sctp/sm_statefuns.c

## Purpose

`sm_statefuns.c` implements the SCTP state-machine action functions used by the Linux kernel SCTP stack. The file translates protocol events into ordered `SCTP_CMD_*` side effects on a `struct sctp_cmd_seq`, returning an `enum sctp_disposition` that tells the state-machine engine whether to consume, discard, abort, delete the TCB, report a violation, or signal memory failure.

The code covers the executable behavior behind association setup, cookie handling, duplicate/restart collision handling, shutdown, ABORT, DATA/SACK processing, heartbeats, ECN, PR-SCTP FORWARD-TSN, SCTP-AUTH, ADD-IP ASCONF, stream reconfiguration, ULP primitives, timer expiry, unknown/out-of-the-blue packets, and generic violation paths.

## Important APIs And Data Structures

- Public state handlers follow the common signature:
  `enum sctp_disposition sctp_sf_*(struct net *net, const struct sctp_endpoint *ep, const struct sctp_association *asoc, const union sctp_subtype type, void *arg, struct sctp_cmd_seq *commands)`.
- `struct sctp_cmd_seq` is the central output mechanism. Handlers call `sctp_add_cmd_sf()` with verbs such as `SCTP_CMD_REPLY`, `SCTP_CMD_SEND_PKT`, `SCTP_CMD_NEW_STATE`, `SCTP_CMD_TIMER_START`, `SCTP_CMD_TIMER_STOP`, `SCTP_CMD_ASSOC_FAILED`, `SCTP_CMD_INIT_FAILED`, `SCTP_CMD_PROCESS_SACK`, `SCTP_CMD_GEN_SACK`, `SCTP_CMD_CHUNK_ULP`, and `SCTP_CMD_DELETE_TCB`.
- `struct sctp_chunk` carries parsed inbound chunk state. The handlers validate `chunk_hdr->length`, verification tags, singleton/bundling rules, and then store protocol-specific headers in `chunk->subh.*`.
- `struct sctp_association`, `struct sctp_endpoint`, and `struct sctp_transport` hold association state, socket endpoint state, peer capabilities, timers, congestion/retransmission state, transport paths, and SCTP-AUTH/ADD-IP/PR-SCTP capability flags.
- Helper APIs inside this file include `sctp_chunk_length_valid()`, `sctp_err_chunk_valid()`, `sctp_sm_pull_sack()`, `sctp_abort_pkt_new()`, `sctp_ootb_pkt_new()`, `sctp_ootb_pkt_free()`, `sctp_send_stale_cookie_err()`, `sctp_stop_t1_and_abort()`, `sctp_sf_abort_violation()`, and `sctp_eat_data()`.
- Major exported handlers include `sctp_sf_do_5_1B_init`, `sctp_sf_do_5_1C_ack`, `sctp_sf_do_5_1D_ce`, `sctp_sf_do_5_1E_ca`, `sctp_sf_do_5_2_4_dupcook`, `sctp_sf_do_9_1_abort`, `sctp_sf_do_9_2_shutdown`, `sctp_sf_eat_data_6_2`, `sctp_sf_eat_sack_6_2`, `sctp_sf_do_asconf`, `sctp_sf_do_asconf_ack`, `sctp_sf_do_reconf`, `sctp_sf_eat_auth`, primitive handlers, and timer handlers.

## Control Flow

Most chunk handlers follow a consistent pattern:

1. Verify the SCTP verification tag, using normal verification (`sctp_vtag_verify()`), exception rules (`sctp_vtag_verify_either()`), or OOTB-specific handling.
2. Validate chunk length, singleton constraints, and parameter lengths before pulling data out of the skb.
3. Parse protocol-specific headers from `chunk->skb->data` and update `chunk->subh`.
4. Use SCTP helper constructors such as `sctp_make_init_ack()`, `sctp_make_cookie_ack()`, `sctp_make_shutdown()`, `sctp_make_shutdown_ack()`, `sctp_make_abort()`, `sctp_make_op_error()`, `sctp_make_heartbeat()`, and `sctp_make_heartbeat_ack()` to build replies.
5. Queue state-machine side effects through `sctp_add_cmd_sf()` rather than mutating all state directly.
6. Return an `SCTP_DISPOSITION_*` value that controls packet/chunk continuation and TCB lifetime.

Association setup is split across normal SCTP establishment steps. `sctp_sf_do_prm_asoc()` sends INIT and enters COOKIE-WAIT. `sctp_sf_do_5_1B_init()` validates inbound INIT, builds a temporary association and INIT ACK, then deletes temporary state to preserve cookie-based statelessness. `sctp_sf_do_5_1C_ack()` processes INIT ACK, initializes peer state and AUTH keys, moves to COOKIE-ECHOED, and generates COOKIE ECHO. `sctp_sf_do_5_1D_ce()` unpacks a COOKIE ECHO, rebuilds an association, verifies delayed AUTH if needed, sends COOKIE ACK, moves to ESTABLISHED, starts heartbeat/autoclose timers, and emits ULP notifications. `sctp_sf_do_5_1E_ca()` completes active establishment after COOKIE ACK.

Duplicate INIT and COOKIE ECHO handling implements SCTP collision and restart cases. `sctp_sf_do_unexpected_init()` handles simultaneous or duplicate INITs by creating an INIT ACK with tie-tags without altering the live TCB. `sctp_tietags_compare()` classifies duplicate COOKIE ECHO into actions A, B, C, D, or E. The `sctp_sf_do_dupcook_*()` helpers then handle peer restart, setup collision, stale local cookie, or repeated established cookie behavior.

Data and acknowledgement processing centers on `sctp_sf_eat_data_6_2()`, `sctp_sf_eat_data_fast_4_4()`, `sctp_eat_data()`, and `sctp_sf_eat_sack_6_2()`. DATA handling validates TSNs, receive-window pressure, duplicate/high TSN behavior, ECN CE reporting, invalid streams, stream sequence validation, ULP delivery, reneging, SACK generation, and shutdown-specific immediate SACK/SHUTDOWN responses. SACK handling pulls variable gap/duplicate sections safely, validates cumulative TSN, traces the probe, and delegates queue updates through `SCTP_CMD_PROCESS_SACK`.

Shutdown and abort flows map RFC 9.x behavior into timers and TCB lifecycle commands. SHUTDOWN validates cumulative TSN and transitions to SHUTDOWN-RECEIVED or generates SHUTDOWN ACK when outbound queues are empty. SHUTDOWN ACK and SHUTDOWN COMPLETE stop T2/T5 timers and delete the TCB. ABORT handlers enforce verification-tag exception rules, ignore aborts to deleting addresses, validate embedded error causes, notify the ULP, update stats, and fail/delete the association.

Extension handling is capability-aware. ASCONF requires peer ADD-IP capability and AUTH unless `addip_noauth` is set, serializes changes through ASCONF/ASCONF-ACK sequence numbers, caches replies, and manages T4. RECONF walks stream-reset parameters and generates per-parameter responses and ULP events. AUTH verifies HMAC ID, shared key ID, signature length, and digest before marking chunks authenticated. FORWARD-TSN checks PR-SCTP capability and stream-specific validation before advancing peer TSN state and generating SACK.

Timer handlers retransmit or fail associations. T1 INIT/COOKIE reattempt establishment or fail init. T2 retransmits SHUTDOWN/SHUTDOWN ACK and applies failure management. T3 retransmits DATA. T4 retransmits ASCONF. T5 aborts shutdown. Heartbeat, reconf, probe, SACK, and autoclose timers map to their corresponding command sequences.

## Dependencies

- Local SCTP headers: `<net/sctp/sctp.h>`, `<net/sctp/sm.h>`, and `<net/sctp/structs.h>` provide state enums, command verbs, chunk IDs, association structures, stream helpers, timer IDs, and protocol constructors.
- Kernel networking and memory APIs: `struct net`, `struct sock`, skbuff pull/push helpers, route/transport helpers, `GFP_ATOMIC`, socket state checks, and memory-pressure checks.
- Security hooks: `security_sctp_assoc_request()` and `security_sctp_assoc_established()` gate association setup and establishment.
- Crypto and AUTH support: `crypto_memneq()`, HMAC lookup/calculation, shared key lookup, active key initialization, and AUTH peer capability checks.
- Statistics and tracing: `SCTP_INC_STATS`, `SCTP_DEC_STATS`, per-association stats, `pr_debug()`, `net_warn_ratelimited()`, and `trace_sctp_probe()`.

## Integration Points

- `sm_statetable.c` selects these functions for each event type, chunk type, and SCTP association state.
- The command interpreter outside this file consumes `SCTP_CMD_*` entries and performs actual state mutation, packet output, timer control, queue processing, ULP event delivery, and TCB deletion.
- Chunk factory and parser helpers elsewhere in the SCTP stack create protocol replies and validate INIT, ASCONF, RECONF, stream reset, PR-SCTP, AUTH, and data chunks.
- Socket API integration occurs through ULP events such as association change, shutdown, adaptation indication, auth key notification, and received data delivery.
- Net namespace and control-socket integration is used for OOTB responses and temporary transports.

## Risks

- Many paths depend on exact ordering of queued commands. For example, ULP delivery must precede generated SACKs when receive-window updates are needed, and temporary association deletion requires `SCTP_CMD_SET_ASOC` restoration.
- Length validation must happen before skb pulls and parameter walking. Missing a guard can become an out-of-bounds read or malformed-packet crash.
- Verification-tag exception handling differs by chunk type and state. Reusing normal tag checks in OOTB, ABORT, COOKIE ECHO, SHUTDOWN ACK, or SHUTDOWN COMPLETE paths can create interoperability or security bugs.
- Temporary associations are intentionally created and deleted for INIT ACK and duplicate cookie paths. Leaks, early returns, or command-order mistakes can violate stateless-cookie assumptions or corrupt live association state.
- SCTP-AUTH changes failure behavior. If authenticated ABORT is required, malformed packets should often be discarded instead of tearing down the association.
- Extension interactions are dense: ADD-IP, AUTH, PR-SCTP, stream reset, PLPMTUD probes, ECN, and shutdown states can overlap in one packet.
- Statistics and ULP events can become inconsistent if new paths abort/delete associations without mirroring existing counters and notifications.

## Test And Build Signals

- Build signal: compile the kernel SCTP objects with `CONFIG_IP_SCTP` enabled. This file is sensitive to structure definitions and enum values in SCTP headers.
- Static signal: warnings around fallthrough, skb pointer arithmetic, uninitialized `err_chunk`/temporary association cleanup, and switch exhaustiveness are meaningful.
- Protocol tests should cover INIT/INIT ACK/COOKIE ECHO/COOKIE ACK setup, duplicate INIT and duplicate COOKIE ECHO collision cases A-D, stale-cookie retry, ABORT tag exceptions, SHUTDOWN/SACK/T2/T5 behavior, OOTB ABORT/SHUTDOWN COMPLETE replies, malformed length/parameter violations, DATA duplicate/high TSN/no-data/invalid-stream handling, and SACK cumulative TSN bounds.
- Extension tests should cover AUTH HMAC/key failures, ASCONF serial replay/out-of-order behavior, ASCONF-ACK abort conditions, RECONF parameter walking, FORWARD-TSN with and without PR-SCTP capability, and PLPMTUD heartbeat probes.
- Runtime signals include SCTP MIB counters, ULP notifications, tracepoint `trace_sctp_probe`, timer retransmission behavior, packet discard counters, and lack of TCB leaks across failed or duplicate establishment paths.
