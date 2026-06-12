# Research: sources/linux/drivers/acpi/apei/erst-dbg.c

## Purpose
This file provides a privileged debug/testing character device for ERST persistent error records. It lets an administrator iterate records, read raw CPER blobs, write new records, and issue a small ioctl set for record count and erase operations.

## Important APIs/data structures
- `erst_dbg_open()`, `erst_dbg_read()`, `erst_dbg_write()`, and `erst_dbg_ioctl()` implement the miscdevice interface.
- `erst_dbg_buf` plus `erst_dbg_mutex` provide a shared, serialized staging buffer.
- The miscdevice is registered as `erst_dbg` with `erst_dbg_ops`.

## Control flow
- `erst_dbg_init()` aborts if ERST is disabled, otherwise registers the miscdevice.
- `open` starts record-id iteration with `erst_get_record_id_begin()`, and `release` closes it with `erst_get_record_id_end()`.
- `read` walks record IDs, skips records that disappeared concurrently, resizes the buffer if needed, and copies the raw record to userspace.
- `write` requires `CAP_SYS_ADMIN`, validates the CPER record length field against the supplied payload, then writes it through `erst_write()`.
- `ioctl` maps directly to `erst_clear()` and `erst_get_record_count()`.

## Dependencies
- Depends entirely on the ERST core exports in `erst.c`, plus miscdevice, uaccess, and APEI userspace ABI definitions.

## Integration points
- Meant for low-level firmware/kernel validation and manual inspection of persistent error storage.
- Shares ERST iteration and storage semantics with pstore-backed users of the same core.

## Risks
- Raw CPER writes are powerful and can corrupt persistent error storage if malformed records are injected.
- Global shared buffer plus serialized access avoids concurrent corruption, but the interface still trusts privileged callers to provide sensible content.
- Record iteration must tolerate races with other clear/read paths, which is why `-ENOENT` is retried.

## Test/build signals
- Runtime availability is the presence of `/dev/erst_dbg`.
- Failing init with `ERST support is disabled.` or read/write warnings about oversized records are useful diagnostics.
