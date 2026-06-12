# Research: sources/linux/drivers/s390/char/sclp_sd.c

## Purpose
Implements SCLP Store Data support and a firmware sysfs interface for retrieving Store Data entities, currently a configuration entity.

## Important APIs/Data Structures
Defines `struct sclp_sd_evbuf`, `sclp_sd_sccb`, `sclp_sd_data`, `sclp_sd_listener`, and `sclp_sd_file`. A listener queue matches asynchronous Store Data responses by event ID. Sysfs objects expose `reload` and binary `data` files under `/sys/firmware/sclp_sd/`.

## Control Flow
Init registers send/receive masks for `EVTYP_STORE_DATA`, creates the `sclp_sd` kset, creates the `config` file object, and schedules an async initial update. `sclp_sd_store_data()` first asks for entity size, allocates vmalloc data and an ASCE mapping, then requests data. `sclp_sd_sync()` sends the SCCB, handles immediate or asynchronous completion, waits with timeout, and maps event status. Reload updates data under a mutex and emits KOBJ_CHANGE.

## Dependencies
Depends on SCLP core, completions, async scheduling, kobjects/sysfs binary attributes, vmalloc, base ASCE allocation/free, timeouts, and firmware kobject.

## Integration Points
Userspace reads Store Data contents through firmware sysfs and can trigger reloads. SCLP event receiver completes matching in-flight requests.

## Risks
Interrupted/time-out data transfers attempt a HALT request; if halt fails, the code warns about leaked data. ASCE mappings and vmalloc buffers must be freed on all paths. Data access is serialized by per-file mutex.

## Test/Build Signals
Runtime signals include `/sys/firmware/sclp_sd/config/data`, KOBJ_CHANGE on update, Store Data response status zero, `-ENOENT` for absent entity, and timeout handling.
