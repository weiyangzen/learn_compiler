# Research: sources/linux/include/linux/u64_stats_sync_api.h

## Purpose
This compatibility header forwards users to `linux/u64_stats_sync.h`.

## Important APIs/data structures
- It contains a single include of `linux/u64_stats_sync.h`.
- All public APIs and data structures come from the included synchronization header.

## Control flow
There is no local control flow. Inclusion simply exposes the u64 stats synchronization API.

## Dependencies
The only dependency is `linux/u64_stats_sync.h`.

## Integration points
It integrates existing include sites with the current u64 stats synchronization implementation without duplicating declarations.

## Risks
Any behavior or build risk is inherited from `u64_stats_sync.h`. The header must remain lightweight to avoid include-order surprises.

## Test/build signals
Signals include include-site compilation and equivalence with directly including `linux/u64_stats_sync.h`.
