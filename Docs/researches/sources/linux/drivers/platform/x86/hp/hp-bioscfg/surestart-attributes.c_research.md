# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/surestart-attributes.c

## Purpose

`surestart-attributes.c` exposes HP Sure Start audit-log data through hp-bioscfg sysfs files. It provides read-only log count metadata and raw log entry bytes.

## Important APIs/Data Structures

- `LOG_MAX_ENTRIES` is 254 for 16-byte entries fitting within a page-sized sysfs read.
- `LOG_ENTRY_SIZE` is 16 bytes, even though the firmware query reads 128 bytes per log entry.
- Sysfs files are `audit_log_entry_count` and `audit_log_entries`.
- Queries use `HPWMI_SURESTART_GET_LOG_COUNT` and `HPWMI_SURESTART_GET_LOG` through `hp_wmi_perform_query()`.

## Control Flow

`hp_populate_sure_start_data()` stores the kobject and creates the sysfs group. Reading `audit_log_entry_count` queries firmware for count and returns `count,entry_size,max_entries`. Reading `audit_log_entries` first obtains the count, refuses reads that would exceed `PAGE_SIZE`, then loops entries from newest to oldest, querying one 128-byte record at a time and copying the first 16 bytes into the sysfs buffer. Cleanup removes the sysfs group.

## Dependencies

The file depends on `bioscfg.h`, WMI query transport, sysfs/kobject APIs, and fixed Sure Start firmware command semantics.

## Integration Points

Sure Start is added as a synthetic object under the main hp-bioscfg `attributes` kset by `bioscfg.c`; it is not populated from a normal type-specific BIOS attribute GUID.

## Risks

The sysfs `show()` path is bounded by a page and only returns partial logs if an entry query fails. `hp_exit_sure_start_attributes()` assumes `sure_start_attr_kobj` is valid. Firmware changes to log entry size or count semantics would require updating the fixed constants.

## Test/Build Signals

Runtime checks should verify `audit_log_entry_count` formatting, raw `audit_log_entries` size, behavior when count exceeds the page limit, partial-read behavior after query failures, and safe unload on systems without Sure Start support.
