# Research: sources/linux/include/net/netns/unix.h

## Purpose
Defines UNIX-domain socket namespace state: socket hash table storage and datagram queue sysctl.

## Important APIs/Data Structures
`struct unix_table` contains lock and bucket arrays. `struct netns_unix` stores the table, `sysctl_max_dgram_qlen`, and sysctl header.

## Control Flow
Namespace initialization allocates the UNIX socket table and sysctl. Socket bind/lookup paths hash into buckets protected by per-bucket locks; datagram behavior consults the queue length sysctl.

## Dependencies
Depends on spinlocks, hlist buckets, and sysctl headers.

## Integration Points
Embedded in `struct net` for AF_UNIX socket lookup and tuning.

## Risks
Bucket locks and table lifetime must cover socket insertion/removal and namespace teardown. Queue length sysctl affects application-visible datagram behavior.

## Test/Build Signals
Runtime signals include successful UNIX socket lookup within namespace, datagram queue limit enforcement, and sysctl cleanup.
