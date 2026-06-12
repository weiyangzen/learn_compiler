# Research: sources/linux/drivers/md/dm-ima.h

## Purpose

`dm-ima.h` declares the Device Mapper IMA measurement state and hook functions. It also provides no-op inline implementations when `CONFIG_IMA` is disabled, allowing Device Mapper core code to call measurement hooks unconditionally.

## Important APIs/Data Structures

- Buffer-size constants define the maximum generated measurement sizes for full IMA records, device metadata, target metadata, target data, and capacity strings.
- `DM_IMA_VERSION_STR` stringifies `DM_VERSION_MAJOR`, `DM_VERSION_MINOR`, and `DM_VERSION_PATCHLEVEL` into the `dm_version=...;` prefix used in measurements.
- `struct dm_ima_device_table_metadata` stores device metadata, its length, target count, and the SHA-256 table hash string plus length.
- `struct dm_ima_measurements` stores active and inactive table metadata plus the cached dm version string length.
- Hook declarations cover reset, table load, device resume, device remove, table clear, and device rename.

## Control Flow

- With `CONFIG_IMA`, this header exposes real functions implemented in `dm-ima.c`.
- Without `CONFIG_IMA`, every hook is an inline no-op, so lifecycle callers do not need conditional compilation.
- Active and inactive table slots support a table-load/resume lifecycle: new table data is measured into inactive state, then moved to active state when the mapped device resumes with a table swap.

## Dependencies

- Requires Device Mapper version macros and forward-visible types such as `struct mapped_device` and `struct dm_table` from including contexts.
- The implementation side depends on IMA and SHA-256 support, but this header hides that dependency behind `CONFIG_IMA`.

## Integration Points

- Included by Device Mapper core lifecycle code and by `dm-ima.c`.
- Target status callbacks use `STATUSTYPE_IMA` to populate the target-data portion consumed by the table-load hook.
- The measurement state is embedded in `struct mapped_device` as `md->ima`.

## Risks

- Buffer sizes are part of the implicit measurement contract; increasing target output without considering these limits can cause splitting or skipped details.
- No-op stubs mean missing `CONFIG_IMA` produces no runtime measurement signal rather than an error.
- Pointer ownership between active and inactive state is handled in the implementation, so fields should not be manipulated by unrelated code.

## Test/Build Signals

- Build signals should cover both `CONFIG_IMA=y` and `CONFIG_IMA=n`; the latter must compile with inline stubs only.
- Runtime measurement tests require `CONFIG_IMA` and should observe the event names produced by `dm-ima.c`.
- Structural tests should confirm active/inactive metadata lengths and hash lengths are maintained consistently through table load, resume, clear, rename, and remove.
