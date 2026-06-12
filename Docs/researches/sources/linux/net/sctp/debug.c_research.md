# Research: sources/linux/net/sctp/debug.c

## Purpose
`debug.c` maps SCTP numeric identifiers to printable strings for debugging and tracing. It covers chunk IDs, association states, event types, state-machine dispositions, primitive events, other events, and timeout IDs.

## Important APIs/Data Structures
The file defines lookup tables `sctp_cid_tbl`, `sctp_state_tbl`, `sctp_evttype_tbl`, `sctp_status_tbl`, `sctp_primitive_tbl`, `sctp_other_tbl`, and `sctp_timer_tbl`. Exported lookup-style functions are `sctp_cname()`, `sctp_pname()`, `sctp_oname()`, and `sctp_tname()`.

## Control Flow
Each lookup function checks whether the numeric subtype is within a known base range and returns the matching string. Extended chunk IDs are handled by explicit switch cases in `sctp_cname()`. Unknown values return stable fallback strings. `sctp_tname()` uses `BUILD_BUG_ON()` to ensure the timeout table length matches the SCTP timeout enum boundary.

## Dependencies
The only included project header is `<net/sctp/sctp.h>`, which provides SCTP enum values, subtype union fields, and array-size constants. The code depends on enum/table synchronization with the rest of the SCTP stack.

## Integration Points
State-machine debug logs, dynamic debugging, trace-style messages, and diagnostics can use these tables/functions to print readable SCTP names. The file is always included in the SCTP core object list through the SCTP Makefile.

## Risks
Lookup tables can become stale when SCTP enums gain new values. Some tables are externally visible constant arrays, so array ordering must remain aligned with enum definitions. Only the timeout table has a compile-time size assertion; other tables rely on manual maintenance and range checks.

## Test/Build Signals
Build coverage catches the timeout table size assertion. Runtime/debug validation includes enabling SCTP dynamic debug and observing meaningful names for base and extended chunks, primitive events, other events, states, dispositions, and timers. Adding new SCTP enum values should include table updates and a build check.
