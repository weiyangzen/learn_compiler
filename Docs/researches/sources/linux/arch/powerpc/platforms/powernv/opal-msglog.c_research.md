# Research: sources/linux/arch/powerpc/platforms/powernv/opal-msglog.c

## Purpose
`opal-msglog.c` exposes the OPAL in-memory console/message log to Linux and, when available, to userspace via `/sys/firmware/opal/msglog`.

## Important APIs/Data Structures
- `struct memcons`: firmware-owned circular console buffer descriptor with magic, physical buffer pointers, sizes, and producer positions.
- `memcons_copy()`: safe reader that handles wraparound, ordering, and sanity checking.
- `memcons_init()`: validates the memory console DT property and magic number.
- `opal_msglog_attr`: read-only sysfs binary attribute exposing the log.

## Control Flow
- `opal_msglog_init()` looks up `ibm,opal-memcons` from `opal_node`, validates the console structure, and records total size.
- `opal_msglog_sysfs_init()` later creates the `msglog` sysfs bin file under `opal_kobj` if initialization succeeded.
- Reads flow through `opal_msglog_read()` to `opal_msglog_copy()` and then `memcons_copy()`.
- `memcons_copy()` reads `out_pos`, uses an acquire-style barrier, handles wrapped and non-wrapped segments, and copies bytes with `memory_read_from_buffer()`.

## Dependencies
- OPAL device tree node populated by `opal.c`.
- Linux sysfs binary attributes, OF parsing, barriers, and `memory_read_from_buffer()`.
- `phys_to_virt()` access to firmware-shared console buffers.

## Integration Points
- `opal.c` calls `opal_msglog_init()` before sysfs setup and `opal_msglog_sysfs_init()` after `opal_kobj` exists.
- Other code can also use `memcons_copy()` or `opal_msglog_copy()` directly for internal log extraction.

## Risks
- The implementation trusts the firmware memory console physical pointers after basic magic validation.
- Corrupt `out_pos` beyond buffer size aborts reads with `-EINVAL`.
- This is read-only visibility into firmware-owned state; stale or racing data is possible by design.

## Test/Build Signals
- Successful initialization is visible by the absence of memcons warnings and presence of `/sys/firmware/opal/msglog`.
- Build/use signal also includes successful creation of `opal_kobj` in `opal.c`.
