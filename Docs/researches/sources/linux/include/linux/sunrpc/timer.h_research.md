# Research: sources/linux/include/linux/sunrpc/timer.h

## Purpose
Declares RTT estimation and retransmission timeout helpers for RPC transports.

## Important APIs/data structures
`struct rpc_rtt` stores default timeout, smoothed RTT, smoothed deviation, and timeout counters for five timer classes. APIs include `rpc_init_rtt()`, `rpc_update_rtt()`, `rpc_calc_rto()`, `rpc_set_timeo()`, and `rpc_ntimeo()`.

## Control flow
Transports initialize RTT state, update it with measured round-trip samples, calculate RTO values per timer class, and adjust bounded timeout counters as retries occur or recover.

## Dependencies
Depends on atomic type declarations and RPC transport callers for timer-class selection.

## Integration points
Used by RPC client transports, procedure metadata timers, retransmission logic, and metrics around timeout behavior.

## Risks
Timer index zero is special and bypasses timeout counters; other indexes are offset by one. Bad RTO calculation can create excessive retransmits or slow recovery.

## Test/build signals
Network loss/retransmit tests, procedure-specific timeout behavior, NFS soft/hard mount timeout tests, and RTT metric sanity are relevant signals.
