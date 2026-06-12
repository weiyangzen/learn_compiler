# Research: sources/linux/drivers/virt/coco/guest/tsm-mr.c

## Purpose
Provides a reusable sysfs binary-attribute implementation for Trusted Security Module measurement registers. It creates a `measurements` attribute group from provider-supplied MR definitions and handles read caching, refresh, and writable extend-like operations.

## Important APIs/Data Structures
Exports `tsm_mr_create_attribute_group()` and `tsm_mr_free_attribute_group()`. Internal `struct tm_context` stores an rwsem, generated `attribute_group`, provider `struct tsm_measurements`, cache sync state, and `struct bin_attribute` array. Provider MR definitions use `struct tsm_measurement_register` flags such as live, readable, writable, nohash, and hash algorithm.

## Control Flow
Creation validates MR definitions, computes names of the form `name:hash` unless `TSM_MR_F_NOHASH` is set, builds one allocation for attributes and names, and initializes per-MR read/write callbacks. Reads refresh provider state only when reading a live MR while the cache is stale, then copy from `mr_value + off`. Writes reject partial writes, call provider `write()`, mark the cache stale, and trace the write.

## Dependencies
Depends on sysfs binary attributes, rwsems, `linux/tsm-mr.h`, `CRYPTO_HASH_INFO` hash names, and tracepoints from `trace/events/tsm_mr.h`.

## Integration Points
TDX initializes an MR table and passes it to `tsm_mr_create_attribute_group()` as a miscdevice attribute group. Other CoCo providers can reuse the same helper for architecture-specific measurement registers.

## Risks
Provider memory backing `tm` and `mr_value` must outlive the attribute group. The cache-staleness flag is global rather than per-MR, so one writable MR invalidates all live cached values. Offset/count safety relies on sysfs bin attribute bounds. Duplicate generated names are rejected to avoid sysfs collisions.

## Test/Build Signals
Validation should cover invalid MR definitions, duplicate names, live MR refresh behavior, full-size-only writes, tracepoint generation, and provider teardown after `tsm_mr_free_attribute_group()`.
