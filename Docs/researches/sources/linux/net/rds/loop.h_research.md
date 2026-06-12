# Research: sources/linux/net/rds/loop.h

## Purpose
`loop.h` declares the RDS loopback transport interface used by the RDS core and module setup/teardown code.

## Important APIs/Data Structures
The header exports `rds_loop_transport` plus lifecycle functions `rds_loop_net_init`, `rds_loop_net_exit`, and `rds_loop_exit`.

## Control Flow
No executable control flow lives in the header. The declarations support a sequence where per-net operations are registered, loopback is used as a transport for local connections, per-net exit kills matching loop connections, and module exit calls `rds_loop_exit` to mark unloading and destroy remaining loopback connections.

## Dependencies
`loop.h` relies on `struct rds_transport` being known to users that include it directly or indirectly alongside `rds.h`.

## Integration Points
Transport registration/selection code references `rds_loop_transport`; namespace setup calls the net init/exit functions; module shutdown calls `rds_loop_exit`.

## Risks
The header is intentionally small, so risk is mostly lifecycle ordering: callers must not use `rds_loop_transport` after `rds_loop_exit` begins reporting unloading through the transport callback.

## Test/Build Signals
Build signals include successful linkage of loopback lifecycle functions and transport symbol. Runtime signals come from loopback send/receive and network namespace teardown tests.
