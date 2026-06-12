# Research: sources/linux/arch/powerpc/platforms/powernv/opal-elog.c

## Purpose
This file exposes OPAL error logs (notably PELs) through sysfs. It listens for firmware log-available events, creates one kobject per pending log, allows userspace to read raw log bytes, and acknowledges consumed logs back to OPAL.

## Important APIs/Data Structures
- `struct elog_obj`: per-log kobject containing ID, type, size, cached buffer, and `raw` binary attribute.
- `create_elog_obj()`: constructs and publishes one log object.
- `raw_attr_read()`: returns the raw error-log payload, lazily re-reading it if needed.
- `elog_event()`: threaded IRQ handler for new OPAL log notifications.
- `opal_elog_init()`: initializer that creates the top-level kset and registers the event IRQ.
- Sysfs attributes `id`, `type`, and `acknowledge`.

## Control Flow
- `opal_elog_init()` exits if firmware lacks `OPAL_ELOG_READ`, otherwise it creates `/sys/firmware/opal/elog`, requests the OPAL error-log-available event IRQ, and optionally asks OPAL to resend pending logs.
- On an error-log event, `elog_event()`:
  - Calls `opal_get_elog_size()` to fetch ID, size, and type.
  - Caps size at `OPAL_MAX_ERRLOG_SIZE`.
  - Avoids duplicates by checking the kset.
  - Creates a new log object.
- `create_elog_obj()`:
  - Allocates the object and pre-reads the log when possible.
  - Publishes a `raw` binary file plus metadata attributes.
  - Uses the same reference-lifetime pattern as `opal-dump.c` to avoid a race between `acknowledge` and `kobject_uevent()`.
- Reading `raw` returns cached bytes if present; otherwise it allocates a buffer and retries `opal_read_elog()`.
- Writing `acknowledge` self-removes the attribute, sends `opal_send_ack_elog(id)`, and releases the kobject.

## Dependencies
- OPAL error-log APIs (`opal_read_elog`, `opal_send_ack_elog`, `opal_get_elog_size`, `opal_resend_pending_logs`).
- Sysfs/kobject/kset infrastructure, threaded IRQ handling, and slab/vmalloc-style buffer management.

## Integration Points
- Publishes OPAL logs under the firmware sysfs hierarchy.
- Integrates with userspace error-log daemons that consume uevents and raw PEL content.
- Relies on OPAL event delivery for log discovery.

## Risks
- Like `opal-dump.c`, object lifetime is race-prone without careful reference accounting.
- Log reads may fail transiently; the file tolerates this by keeping `buffer == NULL` and retrying on later reads.
- Size limiting protects memory use but can truncate unexpectedly large firmware logs.

## Test/Build Signals
- Present in the unconditional PowerNV object list, but functionality depends on runtime `OPAL_ELOG_READ` support.
- Successful initialization produces the `elog` kset and an OPAL event IRQ registration.
- Runtime signals include per-log sysfs objects and raw binary data readable after firmware log notifications.

