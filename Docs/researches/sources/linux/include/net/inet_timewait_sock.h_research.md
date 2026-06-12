# Research: sources/linux/include/net/inet_timewait_sock.h

## Purpose
Defines the compact INET TIME_WAIT socket representation and APIs for allocation, scheduling, hashing, unhashing, purging, and namespace access.

## Important APIs/Data Structures
`struct inet_timewait_sock` embeds `sock_common` first and maps many `tw_*` aliases to common fields. It stores mark, substate, receive window scale, source port, transparency, flowlabel, timestamp flags, connect-bind flag, TOS/TClass, txhash, priority, entry timestamp, timer, bind buckets, optional PSP association, and optional transmit validation hook.

## Control Flow
Connection teardown allocates a timewait socket from a full socket, performs hashdance scheduling into hash tables, arms or rearms the timewait timer, and later deschedules, unhashes, frees, or purges it. Namespace helpers read/write the embedded possible-net field.

## Dependencies
Depends on list/timer/workqueue/types, `inet_sock`, generic sock, TCP states, timewait infrastructure, and atomics.

## Integration Points
Used by TCP timewait lifecycle, INET hash tables, bind bucket ownership, connect conflict checks, and namespace teardown.

## Risks
The first member layout constraint is critical for treating timewait entries like sockets in hash tables. Timewait sockets are not full sockets; callers must not access `inet_sock` fields directly beyond stored aliases. Timer and hashdance ordering affects port reuse correctness.

## Test/Build Signals
Signals include TCP close into TIME_WAIT, port reuse after timeout, timewait recycling/purge during namespace teardown, bind bucket unhash behavior, and lookup paths correctly rejecting full-socket assumptions.
