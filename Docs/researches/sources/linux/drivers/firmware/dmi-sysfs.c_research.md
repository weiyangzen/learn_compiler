# Research: sources/linux/drivers/firmware/dmi-sysfs.c

## Purpose
This file exports the firmware’s full DMI/SMBIOS table contents through sysfs under `/sys/firmware/dmi/entries/...`. It creates one kobject per DMI entry instance, exposes generic metadata and a raw binary view for every entry, and adds specialized decoding for selected entry types, notably the System Event Log (type 15). The result is a userspace-facing read-only map of parsed SMBIOS structures without requiring direct firmware-table access.

## Important APIs and Data Structures
- `struct dmi_sysfs_entry`: core per-entry object holding the copied `struct dmi_header`, its sysfs kobject, instance number, positional index, list node, and optional child kobject for specializations.
- `entry_list` plus `entry_list_lock`: global registry used for cleanup across lazy kobject teardown.
- `struct dmi_sysfs_attribute` and `struct dmi_sysfs_mapped_attribute`: wrappers for generic attributes and attributes that need the current live DMI entry remapped via `dmi_walk()`.
- `find_dmi_entry()` and `find_dmi_entry_helper()`: central lookup path that re-walks the firmware table to find the Nth instance of a given entry type before serving mapped attributes or raw reads.
- `dmi_entry_length()`: computes total entry size including trailing string space.
- Type-15 specialization:
  - `struct dmi_system_event_log`
  - `dmi_sysfs_sel_*` generated attribute show functions
  - `raw_event_log` binary attribute
  - IO access helpers `read_sel_8bit_indexed_io`, `read_sel_2x8bit_indexed_io`, `read_sel_16bit_indexed_io`
  - physical-memory reader `dmi_sel_raw_read_phys32()`
- Generic binary/raw access:
  - `raw_read()` exposes the whole SMBIOS entry bytes.
  - `dmi_entry_raw_read_helper()` uses `memory_read_from_buffer()` for bounded reads.

## Control Flow
Module initialization begins in `dmi_sysfs_init()`:
1. Require `dmi_kobj`; otherwise return `-ENODATA`.
2. Create a child kset named `entries` beneath the firmware DMI kobject.
3. Call `dmi_walk(dmi_sysfs_register_handle, &val)` to enumerate every SMBIOS entry.

`dmi_sysfs_register_handle()` performs the per-entry setup:
1. Allocate `struct dmi_sysfs_entry`.
2. Copy the entry header, assign a per-type instance number from `instance_counts[]`, and assign a global `position_count`.
3. Register a kobject named `<type>-<instance>`.
4. Add the object to `entry_list` for later cleanup.
5. If the entry type is `DMI_ENTRY_SYSTEM_EVENT_LOG`, create a child kobject named `system_event_log`, attach mapped attributes, and add the `raw_event_log` binary file.
6. Add the generic `raw` binary file to the entry itself.

Runtime sysfs reads split into two styles:
- Generic top-level attributes (`length`, `handle`, `type`, `instance`, `position`) are served directly from cached header/metadata via `dmi_sysfs_attr_show()`, gated by `CAP_SYS_ADMIN`.
- Specialized or raw reads use `find_dmi_entry()` to re-find the live entry in the firmware table and operate on the current mapped bytes. This avoids relying on a persistent direct pointer into firmware memory.

For type-15 raw event log access, `dmi_sel_raw_read_helper()` interprets the access method and dispatches:
- I/O-port indexed readers under `CONFIG_HAS_IOPORT`, serialized by `io_port_lock`.
- Physical-memory reads via `dmi_remap()` / `dmi_unmap()`.
- Unsupported GPNV or unknown access methods return `-EIO` and log a rate-limited message.

Shutdown through `dmi_sysfs_exit()` calls `cleanup_entry_list()` and unregisters the kset. Because kobject release is lazy, `cleanup_entry_list()` drops references, while `dmi_sysfs_entry_release()` removes list membership under a spinlock before freeing the entry.

## Dependencies
- Kernel DMI APIs: `dmi_walk`, `dmi_remap`, `dmi_unmap`, `dmi_kobj`, and SMBIOS constants/types.
- Kobject, kset, sysfs attribute and binary-attribute infrastructure.
- Capability checks through `capable(CAP_SYS_ADMIN)`.
- I/O port access helpers (`inb`, `outb`, `outw`) when `CONFIG_HAS_IOPORT` is enabled.
- Memory helpers, slab allocation, and list/spinlock primitives.

## Integration Points
- Exposes the low-level SMBIOS inventory to privileged userspace via `/sys/firmware/dmi/entries`.
- Complements `dmi-id.c`: this file exports raw/full entries, while `dmi-id.c` exports a curated identity subset and modalias.
- The re-walk lookup model means sysfs reads are tied to the firmware table as parsed by the core DMI subsystem rather than to copied full entry payloads.
- System event log support bridges SMBIOS metadata with actual hardware-backed log retrieval through I/O ports or mapped physical memory.

## Risks
- Access is admin-only, but the file still directly reads hardware-backed event-log storage; unsupported or buggy firmware access-method values can still generate noisy `-EIO` paths.
- The design stores only the DMI header plus indexing metadata and re-walks the table later; if firmware visibility changes unexpectedly, reads can fail with `-EIO` because the original entry “disappeared.”
- Type-15 raw access depends on correct access-method interpretation and uses direct I/O or memory mapping, so platform quirks here are higher risk than ordinary string exports.
- Cleanup is complicated by lazy kobject release, which is why `entry_list` is globally tracked; incorrect lifetime handling would risk use-after-free or leaks.
- All generic attribute reads require `CAP_SYS_ADMIN`; any policy change here would materially widen or narrow exposure of firmware data.

## Test/Build Signals
- Build-time signal depends on DMI firmware support and, for some paths, `CONFIG_HAS_IOPORT`.
- Runtime signal is the presence of `/sys/firmware/dmi/entries/<type>-<instance>/` directories with metadata attributes and a `raw` file.
- Type 15 entries should additionally expose a `system_event_log/` child with decoded attributes and `raw_event_log`.
- Failure modes include init returning `-ENODATA` when `dmi_kobj` is absent, `-ENOMEM` during registration, or per-read `-EACCES`/`-EIO` from permission or mapping issues.
