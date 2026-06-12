# Research: sources/linux/net/sctp/sm_sideeffect.c

## Purpose

`sm_sideeffect.c` is the execution engine for SCTP state-machine side effects. State functions decide what should happen by appending commands to a `struct sctp_cmd_seq`; this file interprets those commands and performs concrete mutations such as registering or deleting associations, changing states, starting and stopping timers, generating replies, queueing outbound data, processing SACKs, updating congestion/path state, delivering ULP events, and handling retransmission or failure accounting.

The file also provides timer callbacks that translate kernel timer expiration into state-machine events. These callbacks lock the socket, defer work if user context owns the socket, hold or release association/transport references, and call `sctp_do_sm` with timeout or other synthetic event types.

## Important APIs and Data Structures

The top-level public entry point is `sctp_do_sm`. It looks up the state function with `sctp_sm_lookup_event`, initializes a command sequence, runs the state function, and hands the resulting commands to `sctp_side_effects`. `sctp_side_effects` first runs `sctp_cmd_interpreter`, then interprets the state function disposition such as consume, discard, no memory, abort, delete TCB, violation, not implemented, or bug.

The central internal API is `sctp_cmd_interpreter`. It loops over `struct sctp_cmd` objects from `sctp_next_cmd(commands)` and switches on `cmd->verb`. The command payload is carried in `cmd->obj`, which may hold an association, chunk, packet, transport, timeout id, state, message, event, integer, or error code. The interpreter tracks a local cork flag so multiple reply chunks produced by a single event can be bundled through the association outqueue and uncorked at packet boundaries.

Timer APIs exported or registered here include `sctp_generate_t3_rtx_event`, `sctp_generate_heartbeat_event`, `sctp_generate_proto_unreach_event`, `sctp_generate_reconf_event`, `sctp_generate_probe_event`, and `sctp_timer_events[]`, which maps association timer ids to callback functions for T1 cookie, T1 init, T2 shutdown, T4 RTO, T5 shutdown guard, SACK, and autoclose. `sctp_generate_timeout_event` is the shared association-timer path.

Important helper routines include `sctp_gen_sack`, `sctp_do_ecn_ce_work`, `sctp_do_ecn_ecne_work`, `sctp_do_ecn_cwr_work`, `sctp_do_8_2_transport_strike`, `sctp_cmd_init_failed`, `sctp_cmd_assoc_failed`, `sctp_cmd_process_init`, `sctp_cmd_hb_timers_start`, `sctp_cmd_hb_timers_stop`, `sctp_cmd_t3_rtx_timers_stop`, `sctp_cmd_transport_on`, `sctp_cmd_process_sack`, `sctp_cmd_setup_t2`, `sctp_cmd_new_state`, `sctp_cmd_delete_tcb`, `sctp_cmd_setup_t4`, `sctp_cmd_process_operr`, `sctp_cmd_del_non_primary`, notification helpers, T1 backoff handling, and `sctp_cmd_send_msg`.

The main data structures mutated here are `struct sctp_association`, `struct sctp_transport`, `struct sctp_outq`, `struct sctp_packet`, `struct sctp_chunk`, `struct sctp_ulpevent`, `struct sctp_tsnmap`, stream scheduler state, socket state, association timers, transport timers, congestion window/RTO fields, error counters, and peer capability flags.

## Control Flow

Normal event handling begins in `sctp_do_sm`. The function receives an event type, subtype, current state, endpoint, association, event argument, and allocation mask. It locates the matching state-table entry, runs the state function, then invokes `sctp_side_effects`. Debug macros log before and after the state function and after side-effect processing.

`sctp_side_effects` always attempts to run the command interpreter first. After the command loop, it maps dispositions to final behavior: discard logs an ignored event, no-memory returns `-ENOMEM`, delete or abort clears the caller-visible association pointer, consume does nothing further, violation and not-implemented paths log, and bug/impossible dispositions escalate.

`sctp_cmd_interpreter` is the core control-flow hub. It optionally treats `event_arg` as the inbound chunk for non-timeout events, then processes commands sequentially. Construction commands call chunk factory functions from `sm_make_chunk.c` and enqueue reply commands. Queueing commands cork and tail chunks/messages to `asoc->outqueue`. Timer commands start, restart, reduce, or delete association timers while balancing association references. Transport commands mark strikes, lower cwnd, process heartbeat ACKs, reset heartbeat/probe timers, stop T3 timers, or switch retransmission paths. State and lifecycle commands add associations to endpoints, change state, purge outqueues, free TCBs, set socket errors, or replace the current association pointer.

SACK handling is split into generation and processing. `sctp_gen_sack` decides whether a SACK is needed immediately based on force, SACK delay disable flags, gaps, duplicate/out-of-order state, and SACK frequency. It either restarts the SACK timer or builds a SACK with `sctp_make_sack`, resets SACK counters, queues the reply, and stops the SACK timer. `sctp_cmd_process_sack` passes inbound SACKs to `sctp_outq_sack`; if nothing remains awaiting acknowledgement, it injects a `SCTP_EVENT_NO_PENDING_TSN` state-machine event.

Timer callbacks follow a common pattern. They derive the association or transport from the timer, lock the socket with `bh_lock_sock`, reschedule shortly if `sock_owned_by_user` is true, skip dead associations where relevant, then call `sctp_do_sm` with the proper timeout or other event subtype and `GFP_ATOMIC`. They store errors in `sk->sk_err` for several timeout paths and release the association or transport reference on exit.

Path failure flow is handled by `sctp_do_8_2_transport_strike`. T3 retransmission or heartbeat timeout commands increment association and transport error counters according to timer type and transport state, mark active transports as partially failed when configured thresholds are crossed, mark transports down after `pathmaxrxt`, optionally move the primary to an active path after `ps_retrans`, and perform exponential RTO backoff. `sctp_cmd_transport_on` is the recovery counterpart for HEARTBEAT ACK: it clears counters, marks inactive/unconfirmed/PF paths up, confirms dst reachability, updates RTO from heartbeat timestamp, restarts the heartbeat timer, and may trigger immediate retransmission.

Failure commands create ULP notifications and cleanup commands. `sctp_cmd_init_failed` reports `SCTP_CANT_STR_ASSOC`, moves to CLOSED, stores the outqueue error, and schedules TCB deletion. `sctp_cmd_assoc_failed` aborts partial delivery, reports `SCTP_COMM_LOST`, optionally sends a max-retrans protocol violation ABORT, moves to CLOSED, stores the error, and deletes the TCB.

## Dependencies

This file depends on kernel skb, socket, IP, GFP, timer, and locking facilities through Linux headers, and on SCTP declarations from `<net/sctp/sctp.h>`, `<net/sctp/sm.h>`, and `<net/sctp/stream_sched.h>`.

It is tightly coupled to SCTP state-table code, chunk construction, outqueue/packet transmission, association/endpoint registries, timers, transport path management, congestion control, TSN maps, ULP queues, stream schedulers, AUTH notifications, and socket style/state helpers. Representative dependencies include `sctp_sm_lookup_event`, `sctp_next_cmd`, `sctp_add_cmd_sf`, `sctp_make_*` constructors, `sctp_outq_tail`, `sctp_outq_cork`, `sctp_outq_uncork`, `sctp_outq_sack`, `sctp_retransmit`, `sctp_retransmit_mark`, `sctp_packet_transmit`, `sctp_assoc_control_transport`, `sctp_assoc_choose_alter_transport`, `sctp_endpoint_add_asoc`, `sctp_association_hold/put/free`, `sctp_transport_hold/put`, and multiple `sctp_ulpevent_make_*` helpers.

The file assumes state functions express all mutations as `SCTP_CMD_*` verbs and that command object types match the verb. It also assumes timer users have taken references before arming timers, so callbacks can release those references after processing.

## Integration Points

`sctp_do_sm` is the main integration point between packet input, socket/user primitives, timers, and the SCTP state table. Anything that wants to drive SCTP state passes an event to this function and receives an integer error result after state transitions and side effects are completed.

The interpreter integrates with `sm_make_chunk.c` by creating protocol responses for commands such as INIT ACK, COOKIE ECHO, SHUTDOWN, SACK, ECN CWR, and max-retrans ABORT. It integrates with the outbound path by corking the outqueue, tailing chunks or data-message fragments, transmitting out-of-the-blue packets, and forcing retransmission paths. It integrates with the inbound/ULP path by delivering data chunks, partial delivery events, remote errors, association-change notifications, adaptation indications, and AUTH notifications.

Timer integration is broad: association timers use `sctp_timer_events[]`; transport-specific timers have direct callbacks for T3 RTX, heartbeat, protocol unreachable, RE-CONFIG, and probe. Commands can start, restart, reduce, and stop timers, and timer callbacks re-enter the same `sctp_do_sm` path, keeping timeout behavior aligned with normal events.

Socket integration appears in state changes and timer callbacks. `sctp_cmd_new_state` updates TCP-style socket states, shutdown flags, wait queues, and state-change callbacks. Timer callbacks lock sockets in bottom-half context and defer if user context is active. `sctp_cmd_set_sk_err` applies errors to one-to-one style sockets.

## Risks

Command ordering is critical. The interpreter mutates `asoc`, can delete the TCB, can switch the active association pointer, and can enqueue additional commands while walking the command sequence. A command emitted in the wrong order by a state function can act on freed association state, leak reply chunks, skip uncorking, or send protocol responses with stale transport choices.

Timer reference balancing is subtle. Timer starts hold associations, timer stops put them, transport timers hold transports on reschedule and put them at callback exit, and callbacks reschedule when the socket is busy. Any imbalance can create leaks or use-after-free defects. Changes to `timer_reduce`, `mod_timer`, or `timer_delete` paths need careful reference auditing.

The local corking logic is a high-impact integration risk. Replies are bundled until the end of the received packet or until a command requires uncorking. Error paths explicitly free pending reply chunks after an interpreter error. Missing an uncork can stall replies; premature uncorking can alter packet bundling and handshake behavior.

Path failure and congestion logic is threshold-sensitive. `sctp_do_8_2_transport_strike`, ECN processing, heartbeat ACK recovery, primary path switching, and RTO backoff all mutate live transport state. Small changes can cause excessive failover, failure to fail over, wrong congestion response, or association teardown after incorrect error counting.

Nested state-machine calls are another risk. Processing an inbound SACK can inject `SCTP_EVENT_NO_PENDING_TSN`, and timers call back into `sctp_do_sm` under socket locking. Reentrancy assumptions, allocation masks (`GFP_ATOMIC` vs caller-provided `gfp`), and command cleanup need to remain consistent.

Disposition handling is intentionally thin and relies on command interpretation for most real work. Adding new dispositions or commands without updating this file can silently log, leak, or fail to execute required protocol actions.

## Test/Build Signals

Build signals include successful compilation of `net/sctp/sm_sideeffect.o`, absence of switch-enum or impossible-command warnings, sparse warnings around pointer/object typing in command payloads, and lockdep or refcount diagnostics around timer callbacks. Because this file is command-dispatch heavy, warnings about fallthrough, uninitialized `cmd->obj` fields, or invalid enum conversions are meaningful.

Runtime validation should exercise association startup and failure, COOKIE ECHO retry, shutdown sequencing, SACK delay and forced SACK generation, inbound SACK processing until no pending TSNs remain, T1/T2/T3/T4/T5/SACK/autoclose timeouts, heartbeat timeout and heartbeat ACK recovery, partial delivery abort, ULP notifications, ECN CE/ECNE/CWR command paths, path failure thresholds including PF and inactive transitions, retransmission path forcing, ASCONF queue purge, and socket state transitions for TCP-style and UDP-style SCTP sockets. KASAN, lockdep, refcount debugging, packetdrill-style protocol traces, and SCTP selftests are useful because many bugs manifest as lifetime, locking, timer, or incorrect packet-bundling behavior rather than straightforward compile failures.
