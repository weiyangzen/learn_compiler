# Research: sources/linux/net/smc/smc_inet.h

## Purpose

`smc_inet.h` declares the lifecycle API for registering and unregistering SMC as `IPPROTO_SMC` in the INET protocol family.

## Important APIs/data structures

- `smc_inet_init()` initializes protocol registration and returns zero on success.
- `smc_inet_exit()` unregisters the protocol registrations.
- The header contains no data structures.

## Control flow

Callers use `smc_inet_init()` during module initialization after lower-level SMC infrastructure is ready, and `smc_inet_exit()` during module teardown before dependent socket state is gone.

## Dependencies

This header has no include dependencies beyond its guard. The implementation in `smc_inet.c` depends on socket and protocol headers.

## Integration points

- Implemented by `smc_inet.c`.
- Used by top-level SMC module initialization and exit code outside this file set.
- The registered protocol objects are consumed by socket creation and by diagnostic dumping.

## Risks

- The API is simple, but initialization ordering matters: CLC/socket helpers used by `smc_inet.c` must already be available.
- Exit ordering must ensure no new sockets are created while core teardown proceeds.

## Test/build signals

- Compile users should resolve `smc_inet_init()` and `smc_inet_exit()` regardless of IPv6 configuration.
- Runtime tests should verify module load/unload and socket creation after registration.
