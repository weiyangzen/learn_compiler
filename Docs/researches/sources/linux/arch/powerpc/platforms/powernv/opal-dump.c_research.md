# Research: sources/linux/arch/powerpc/platforms/powernv/opal-dump.c

## Purpose
This file exposes OPAL platform dumps through sysfs and allows userspace to trigger FSP dumps, read pending dump contents, and acknowledge them back to firmware.

## Important APIs/Data Structures
- `struct dump_obj`: one pending platform dump, including id, type, size, sysfs kobject, binary attribute, and cached buffer.
- `dump_read_info()` and `dump_read_data()`: firmware-facing metadata and content fetchers.
- `create_dump_obj()`: creates the per-dump sysfs object and binary attribute.
- `process_dump()`: threaded IRQ handler for new dump notifications.
- Sysfs attribute handlers:
  - `id`, `type`, `acknowledge`
  - global `initiate_dump`
- `opal_platform_dump_init()`: top-level initializer.

## Control Flow
- `opal_platform_dump_init()` exits early if firmware lacks dump-read support; otherwise it creates `/sys/firmware/opal/dump`, installs the `initiate_dump` attribute group, requests the OPAL dump-available event IRQ, and optionally asks firmware to resend pending notifications.
- On a dump event, `process_dump()`:
  - Calls `dump_read_info()` to get ID, size, and type.
  - Avoids duplicate objects by checking the kset.
  - Calls `create_dump_obj()` for new dumps.
- `create_dump_obj()` allocates and initializes the kobject, sets up a `dump` binary attribute sized to the dump, creates the sysfs file, emits `KOBJ_ADD`, and carefully holds/release references to avoid a uevent-vs-ack race.
- Reading the `dump` binary attribute:
  - Lazily allocates a `vzalloc()` buffer.
  - Builds an OPAL scatter-gather list.
  - Repeatedly calls `opal_dump_read()` until it succeeds or fails, polling events during `OPAL_BUSY_EVENT`.
  - Caches the data for subsequent reads because firmware cannot currently reread a previously drained dump.
- Writing `acknowledge` removes the sysfs attribute, sends `opal_dump_ack()`, and drops the object reference.
- Writing `initiate_dump=1` invokes `opal_dump_init()` for an FSP dump.

## Dependencies
- OPAL dump tokens (`opal_dump_info`, `opal_dump_info2`, `opal_dump_read`, `opal_dump_ack`, `opal_dump_init`, `opal_dump_resend_notification`).
- Sysfs/kobject/kset infrastructure, threaded IRQs, vmalloc, and OPAL scatter-gather helpers.

## Integration Points
- Publishes dump objects under `opal_kobj`.
- Consumes OPAL event interrupts for dump availability.
- Interacts with user daemons that watch uevents, read dump data, and acknowledge completion.

## Risks
- The file explicitly works around a kobject lifetime race between early acknowledgment and `kobject_uevent()`.
- Partial dump reads are surfaced as `-EIO` and require userspace retry semantics.
- Once a dump is read into memory, the buffer is retained until acknowledgment because firmware cannot currently re-serve it.

## Test/Build Signals
- Built unconditionally in the base PowerNV object list when dump support is present at runtime.
- Initialization success is visible via the `dump` sysfs directory and a registered OPAL event IRQ.
- Runtime validation comes from uevents and readable per-dump `dump` binary files after firmware reports a platform dump.

