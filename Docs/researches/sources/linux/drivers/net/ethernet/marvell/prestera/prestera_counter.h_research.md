# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_counter.h

## Purpose
`prestera_counter.h` declares the Prestera counter subsystem interface used by ACL and other offload clients to allocate counters and retrieve packet/byte statistics.

## Important APIs/Data Structures
The header defines `prestera_counter_stats` and forward-declares `prestera_switch`, `prestera_counter`, and `prestera_counter_block`. It declares init/fini, counter allocation/release, and stats retrieval functions.

## Control Flow
No runtime control flow is implemented in the header. The API defines a lifecycle: initialize per switch, allocate a counter block/id for a client, query stats by block/id, release the counter, then finalize at switch teardown.

## Dependencies
It depends on Linux integer types and Prestera switch state supplied by users. The opaque counter structures keep implementation details private to `prestera_counter.c`.

## Integration Points
`prestera_acl.h` includes this header for count action state, and `prestera_acl.c` uses the API to allocate and read hardware counters for ACL rules.

## Risks
Callers must keep both `prestera_counter_block *` and `counter_id` paired correctly. Stats retrieval returns zeros for unavailable or not-ready counters, so consumers must interpret zero as possibly not yet polled.

## Test/Build Signals
Build signals are matching prototypes between ACL and counter implementation. Runtime signals include successful counter init/fini and nonzero packet/byte stats for active count actions after polling.
