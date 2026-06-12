# Research: sources/linux/net/rds/info.c

## Purpose
`info.c` implements the RDS getsockopt information framework. It lets registered producers copy fixed-size snapshot records into a user buffer and reports required length when the buffer is too small.

## Important APIs/Data Structures
Core APIs are `rds_info_register_func`, `rds_info_deregister_func`, `rds_info_iter_unmap`, `rds_info_copy`, and `rds_info_getsockopt`. Internal state includes `rds_info_funcs[]`, protected by `rds_info_lock`, and `struct rds_info_iterator`, which tracks pinned user pages, a temporary atomic mapping, and page offset.

## Control Flow
Registration stores a producer callback for an option number in the RDS info range. `rds_info_getsockopt` reads the user buffer length, validates address arithmetic, pins writable user pages for nonzero buffers, selects the registered callback, and calls it with an iterator plus length accumulator. The callback fills `struct rds_info_lengths`; if the computed total exceeds the buffer, `getsockopt` returns `-ENOSPC` after writing the required length back to `optlen`, otherwise it returns the per-record size.

## Dependencies
This file includes `rds.h`, which in turn includes `info.h`. It uses page pinning, atomic kmap, user access helpers, and RDS debug infrastructure.

## Integration Points
Stats, connection info, incoming-message info, and transport-specific info producers register callbacks through this interface. `rds_stats_info_copy`, `rds_ib_stats_info_copy`, and receive info copying use `rds_info_copy` to emit records.

## Risks
The registered callback is fetched without taking `rds_info_lock`, so module lifetime and deregistration ordering must prevent use-after-free. Producers must always set `lens.each` and must only copy when `len` is sufficient. Pinned user pages can be large, and copying occurs while producers may hold their own locks.

## Test/Build Signals
Runtime signals are correct `-ENOPROTOOPT` for unregistered options, `-ENOSPC` length probing behavior, successful zero-length probes, and clean page unpinning on all error paths. KASAN or lockdep can help validate callback lifetime and copy contexts.
