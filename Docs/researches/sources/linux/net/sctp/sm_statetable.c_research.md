# Research: sources/linux/net/sctp/sm_statetable.c

## Purpose

`sm_statetable.c` defines the SCTP state-machine dispatch tables. It maps an incoming event type plus subtype plus association state to a `struct sctp_sm_table_entry`, whose `.fn` points to a state function implemented primarily in `sm_statefuns.c` and whose `.name` records the handler symbol for diagnostics.

The file is intentionally declarative. It centralizes policy about which events are valid in each SCTP state, which events are ignored, which are treated as protocol violations or out-of-the-blue packets, and which extension chunk tables are enabled for SCTP features such as ADD-IP, PR-SCTP, RE-CONFIG, AUTH, and padding.

## Important APIs And Data Structures

- `sctp_sm_lookup_event(struct net *net, enum sctp_event_type event_type, enum sctp_state state, union sctp_subtype event_subtype)` is the exported lookup API. It dispatches to chunk, timeout, other-event, or primitive tables.
- `struct sctp_sm_table_entry` contains the selected state function and the handler name string.
- `bug` is a fallback table entry pointing at `sctp_sf_bug`.
- `TYPE_SCTP_FUNC(func)` wraps a handler symbol as `{ .fn = func, .name = #func }`.
- `DO_LOOKUP(_max, _type, _table)` bounds-checks non-chunk subtype indexes and returns `bug` with a warning if the subtype exceeds the declared maximum.
- Tables are two-dimensional arrays indexed first by event subtype and second by `enum sctp_state`, except special one-dimensional tables for PAD and unknown chunk dispatch.
- Major tables are `chunk_event_table`, `addip_chunk_event_table`, `prsctp_chunk_event_table`, `reconf_chunk_event_table`, `auth_chunk_event_table`, `pad_chunk_event_table`, `chunk_event_table_unknown`, `primitive_event_table`, `other_event_table`, and `timeout_event_table`.

## Control Flow

`sctp_sm_lookup_event()` first switches on the event type. Chunk events go through `sctp_chunk_event_lookup()`, while timeout, other, and primitive events use `DO_LOOKUP()` against their fixed matrices. Unknown event types return the `bug` entry.

`sctp_chunk_event_lookup()` first rejects states above `SCTP_STATE_MAX`. It aliases `SCTP_CID_I_DATA` to `SCTP_CID_DATA`, then uses the base chunk table for IDs up to `SCTP_CID_BASE_MAX`. Extension IDs are handled by switch:

- `SCTP_CID_FWD_TSN` and `SCTP_CID_I_FWD_TSN` use the PR-SCTP table.
- `SCTP_CID_ASCONF` and `SCTP_CID_ASCONF_ACK` use ADD-IP tables.
- `SCTP_CID_RECONF` uses the reconfiguration table.
- `SCTP_CID_AUTH` uses the AUTH table.
- `SCTP_CID_PAD` uses the PAD table.
- Unknown chunk IDs use `chunk_event_table_unknown`.

The base chunk table covers DATA, INIT, INIT ACK, SACK, HEARTBEAT, HEARTBEAT ACK, ABORT, SHUTDOWN, SHUTDOWN ACK, ERROR, COOKIE ECHO, COOKIE ACK, ECN ECNE, ECN CWR, and SHUTDOWN COMPLETE. Each macro expands to eight handlers, one for each association state from CLOSED through SHUTDOWN-ACK-SENT.

Primitive tables map ULP actions. Associate is only implemented in CLOSED. Shutdown maps COOKIE-WAIT/COOKIE-ECHOED to init-shutdown cleanup, ESTABLISHED to normal shutdown, later shutdown states to ignore. Abort maps each state to the appropriate abort path. Send is accepted in COOKIE-WAIT, COOKIE-ECHOED, and ESTABLISHED, but reports shutdown/closed errors in other states. Request heartbeat is broadly allowed except CLOSED. ASCONF and RECONF primitives are accepted once established or shutting down, with closed/shutdown-ack states producing errors.

Other-event tables handle `NO_PENDING_TSN` and `ICMP_PROTO_UNREACH`. `NO_PENDING_TSN` advances shutdown progress in ESTABLISHED, SHUTDOWN-PENDING, and SHUTDOWN-RECEIVED. ICMP protocol unreachable aborts only in COOKIE-WAIT and is ignored elsewhere.

Timeout tables map each timer to the only states where expiration is meaningful. Wrong-state timers generally map to `sctp_sf_timer_ignore`; impossible timer/state combinations map to `sctp_sf_bug`. T1 INIT and T1 COOKIE only fire during COOKIE-WAIT and COOKIE-ECHOED respectively. T2 applies in SHUTDOWN-SENT and SHUTDOWN-ACK-SENT. T3 applies to data-bearing states. T4 applies to ESTABLISHED for ASCONF. T5 applies during SHUTDOWN-PENDING and SHUTDOWN-SENT. Heartbeat applies to established receive-capable states, while SACK/autoclose/reconf/probe map to their specific active states.

## Dependencies

- Includes `<linux/skbuff.h>`, `<net/sctp/sctp.h>`, and `<net/sctp/sm.h>`.
- Depends on enum ordering and constants such as `SCTP_NUM_*`, `SCTP_EVENT_*_MAX`, `SCTP_STATE_NUM_STATES`, `SCTP_STATE_MAX`, `SCTP_CID_*`, and `SCTP_STATE_*`.
- Depends on handler declarations from SCTP state-machine headers. The handlers themselves are implemented in `sm_statefuns.c` and related SCTP code.
- Uses `pr_warn()` through `DO_LOOKUP()` for suspicious out-of-range subtype indexes.

## Integration Points

- This file is the dispatch layer between the SCTP state-machine engine and executable state functions.
- It integrates with packet input code by resolving chunk IDs and association state into handlers.
- It integrates with ULP primitive entry points by mapping user/API events to state-specific behavior.
- It integrates with timer callbacks by selecting the correct timer-expiry handler or ignore path for the current association state.
- It integrates with SCTP extension handling by routing extension chunk IDs to dedicated mini tables instead of inflating the base chunk matrix.

## Risks

- Table row order must match SCTP chunk IDs, primitive IDs, other-event IDs, timeout IDs, and state enum order. A header enum change without a table update can silently route events to the wrong handler.
- The matrices are macro-expanded and easy to misread. One misplaced handler affects only a specific event/state pair and may escape broad testing.
- `DO_LOOKUP()` bounds-checks subtypes, but direct chunk base-table indexing assumes base chunk IDs and table row ordering remain aligned.
- Extension chunk routing uses single-row mini tables for some features. New extension chunk IDs need explicit routing in `sctp_chunk_event_lookup()`.
- Mapping events to `sctp_sf_discard_chunk`, `sctp_sf_pdiscard`, `sctp_sf_violation`, or `sctp_sf_ootb` is security-sensitive because those handlers differ in validation, packet discard behavior, and whether they generate replies.
- Timer mappings encode lifecycle assumptions. If state transitions in `sm_statefuns.c` change without adjusting timeout rows, stale timers may retransmit, fail, or ignore incorrectly.

## Test And Build Signals

- Build signal: any missing handler declaration, enum/table size mismatch, or duplicate/invalid initializer should fail compilation when SCTP is built.
- Static review should verify each table has exactly `SCTP_STATE_NUM_STATES` entries per event subtype and that subtype row order matches SCTP header constants.
- Behavioral tests should exercise representative event/state pairs: INIT in CLOSED versus ESTABLISHED, DATA in CLOSED versus ESTABLISHED versus SHUTDOWN-SENT, ABORT in setup and shutdown states, SHUTDOWN ACK in COOKIE-WAIT/COOKIE-ECHOED, unknown chunks with each high-bit action, primitives in closed/setup/established/shutdown states, and each timer in valid and wrong states.
- Extension dispatch tests should confirm I-DATA aliases to DATA, FWD-TSN/I-FWD-TSN share PR-SCTP handling, PAD is discarded in all states, AUTH is processed only through the AUTH table, and unknown chunks reach `sctp_sf_unk_chunk` or OOTB handling as appropriate.
- Runtime diagnostics include `pr_warn()` from out-of-range subtype lookup and `SCTP_DISPOSITION_BUG` from impossible table entries.
