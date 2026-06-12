# Research: sources/linux/include/net/netfilter/nf_conntrack_timestamp.h

## Purpose
This header defines the conntrack timestamp extension for recording flow start and stop times.

## Important APIs and Data Structures
`struct nf_conn_tstamp` stores `start` and `stop` timestamps. Helpers find/add the extension and initialize per-net timestamp settings when enabled; disabled builds use a no-op pernet init.

## Control Flow
When timestamping is enabled, new conntracks can receive the timestamp extension, set the start time on creation, and record stop time when the connection ends.

## Dependencies
It depends on conntrack extensions, per-net conntrack settings, and optional `CONFIG_NF_CONNTRACK_TIMESTAMP`.

## Integration Points
It integrates conntrack with ctnetlink/stat consumers that report flow lifetime.

## Risks
Consumers must handle missing timestamp extensions. Stop time must be set once at the right lifecycle transition to avoid misleading duration reports.

## Test and Build Signals
Build signals include timestamp enabled and disabled configs. Runtime signals include ctnetlink showing start/stop timestamps for tracked flows when enabled.
