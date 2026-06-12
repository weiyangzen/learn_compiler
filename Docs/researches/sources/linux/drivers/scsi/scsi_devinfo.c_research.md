# Research: sources/linux/drivers/scsi/scsi_devinfo.c

## Purpose

`scsi_devinfo.c` implements SCSI device information lists used to attach device-specific quirk flags to devices discovered during scanning. These flags encode known behavior differences or broken firmware behavior, such as LUN scanning restrictions, VPD limitations, queueing limitations, REPORT LUNS preferences, and retry quirks.

The file owns the built-in global device quirk table, command-line and procfs additions, keyed auxiliary devinfo lists, lookup logic, and cleanup. It is a scan-time policy database for the SCSI core.

## Important APIs and Data Structures

- `struct scsi_dev_info_list` stores an 8-byte vendor field, 16-byte model field, `blist_flags_t flags`, a compatibility-match marker, and list linkage.
- `struct scsi_dev_info_list_table` represents one keyed list with a name, key, node in the master list, and per-list entries.
- `scsi_static_device_list[]` is the built-in quirk table loaded into the global list during init.
- `scsi_dev_info_list_add_keyed()` adds an entry to a selected devinfo list and is exported.
- `scsi_get_device_flags_keyed()` finds flags for a vendor/model pair and is exported.
- `scsi_dev_info_add_list()` and `scsi_dev_info_remove_list()` create and destroy keyed lists and are exported.
- `scsi_init_devinfo()` initializes the global list, parses the `scsi_dev_flags` module parameter, loads static entries, and creates `/proc/scsi/device_info` when enabled.
- `scsi_exit_devinfo()` removes procfs state and frees the global list.

Important module parameters are `dev_flags` for comma-separated dynamic entries and `default_dev_flags` for a global fallback.

## Control Flow

Initialization starts in `scsi_init_devinfo()`. It creates the global `SCSI_DEVINFO_GLOBAL` list, parses optional `scsi_dev_flags`, then appends each built-in `scsi_static_device_list` entry as a compatible entry. If procfs support is enabled, it creates `scsi/device_info`.

Adding an entry flows through `scsi_dev_info_list_add_keyed()`. It locates the target list by key, allocates an entry, copies vendor and model strings with either compatible null padding or exact space padding, parses string flags when supplied, rejects flags in `__BLIST_UNUSED_MASK`, and links the entry. Compatible entries go to the tail so earlier dynamic exact entries can override; non-compatible entries go to the head.

Lookup flows through `scsi_dev_info_list_find()`. For compatible entries, it trims leading and trailing spaces from the probed vendor/model, requires exact vendor match, and allows the stored model to be a prefix of the probed model. For non-compatible entries, it compares the padded fixed-width vendor and model fields exactly. `scsi_get_device_flags_keyed()` returns matched flags, zero for missing non-global keyed lists, `sdev->sdev_bflags` if set for the global list, or `scsi_default_dev_flags`.

Procfs support uses `seq_operations` to iterate the master list and each child list. Writes copy at most one page from userspace and parse entries of the form `vendor:model:flag`.

Removal deletes the keyed table from the master list, frees every entry on it, and frees the table.

## Dependencies

This file depends on kernel list management, dynamic allocation, module parameters, procfs, seq files, userspace copy helpers, and `blist_flags_t` definitions from `scsi_devinfo.h`. It also uses SCSI device state from `scsi_device.h` and private SCSI init/exit declarations from `scsi_priv.h`.

The static table is only meaningful in combination with scanning code outside this file that calls `scsi_get_device_flags()` or `scsi_get_device_flags_keyed()` after INQUIRY data is available.

## Integration Points

- SCSI scan code consumes `scsi_get_device_flags()` to populate device behavior flags.
- Low-level drivers or transport code can create keyed lists with `scsi_dev_info_add_list()` and use `scsi_dev_info_list_add_keyed()` for scoped quirks.
- Users can inject global quirks through the `scsi_mod.dev_flags` parameter or `/proc/scsi/device_info` when procfs support is compiled in.
- Error handling and library paths consult device flags indirectly through `sdev->sdev_bflags` and related fields populated from this database.

## Risks

- Vendor and model matching is fixed-width and sensitive to padding mode. Using compatible versus exact entries changes precedence and match semantics.
- The devinfo lists are plain kernel lists without obvious locking in this file. The design assumes initialization or controlled mutation; concurrent procfs writes and lookups would need external safety if expanded.
- `proc_scsi_devinfo_write()` ignores the return value of `scsi_dev_info_list_add_str()` after copying from userspace and returns the original length unless copy or size checks fail.
- Unsupported quirk bits are rejected, so stale user-supplied flag masks can fail after flag definitions change.
- The static table is large and hardware-specific. Removing or broadening entries can affect scan behavior for old or unusual devices.

## Test/Build Signals

- Build coverage should include `CONFIG_SCSI_PROC_FS` both enabled and disabled, because procfs iterator and write paths are conditional.
- Init testing should verify that `scsi_init_devinfo()` creates the global list, parses `dev_flags`, loads static compatible entries, and unwinds through `scsi_exit_devinfo()` on failure.
- Lookup tests should cover exact padded entries, compatible prefix entries, missing keyed lists, global default fallback, and `sdev->sdev_bflags` override behavior.
- Procfs tests should read formatted entries and write valid and invalid `vendor:model:flags` strings.
