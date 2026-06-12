# Research: sources/linux/drivers/md/dm-ioctl.c

## Purpose

This file implements the Device Mapper userspace control interface exposed through `/dev/mapper/control`. It maintains the global mapped-device registry by name, UUID, and device number, dispatches DM ioctl commands, copies and validates userspace parameter blocks, loads and swaps tables, reports status/dependencies, handles target messages, and supports early-boot mapped-device creation.

## Important APIs/Data Structures

- `struct hash_cell` is the registry entry for a mapped device. It holds rbtree nodes for name and UUID lookup, the name/UUID strings, the `mapped_device *`, and the staged inactive table `new_map`.
- `name_rb_tree` and `uuid_rb_tree` store registry entries under `_hash_lock`; `dm_hash_cells_mutex` protects `mdptr` name/UUID access from mapped devices.
- `struct dm_file` stores each control-file poll baseline, `global_event_nr`.
- `ioctl_fn` and `lookup_ioctl()` map `DM_*_CMD` numbers to handlers such as `dev_create()`, `dev_remove()`, `table_load()`, `table_status()`, and `target_message()`.
- `copy_params()`, `validate_params()`, `check_version()`, and `free_params()` form the usercopy and ABI validation layer.
- Public or externally used entry points include `dm_interface_init()`, `dm_interface_exit()`, `dm_deferred_remove()`, `dm_copy_name_and_uuid()`, and `dm_early_create()`.

## Control Flow

- `dm_interface_init()` registers the misc control device at `DM_DIR/DM_CONTROL_NODE`; file operations route open, release, poll, and ioctl requests to this implementation.
- `ctl_ioctl()` enforces `CAP_SYS_ADMIN`, validates the ioctl type and interface version, resolves the command handler, copies parameter data from userspace, validates basic name/UUID rules, invokes the command handler, issues global events for selected mutating commands, and copies results back.
- Registry creation uses `dev_create()` and `dm_hash_insert()` to allocate a `mapped_device`, reject duplicate names or UUIDs, link rbtrees, set `mdptr`, and return status.
- Device lookup prefers UUID, then name, then dev number. `__find_device_hash_cell()` also writes canonical name/UUID and inactive-table presence back into the ioctl parameter block.
- Removal paths call `dm_lock_for_deletion()`, unlink the hash cell, destroy inactive tables, measure IMA state, emit uevents, and finally destroy the mapped device. `dm_hash_remove_all()` repeats until no removable devices remain because mapped devices can depend on other mapped devices.
- Table loading creates a `dm_table`, parses serialized `dm_target_spec` records with `populate_table()`, adds targets, completes the table, validates queue mode and immutable target type, then stages it as `hc->new_map`. Resume swaps the inactive table live with `dm_swap_table()`.
- Status and query paths fill aligned result buffers with device lists, target versions, target status strings, dependency device numbers, or event-driven wait results.
- `target_message()` splits a message string, handles DM-core `@` messages such as deferred-remove cancellation and stats messages, or forwards the message to the target covering the supplied sector.
- `dm_early_create()` bypasses serialized ioctl payload parsing for early boot: it creates the mapped device, builds a table from arrays of target specs and parameter strings, swaps it live, and resumes the device.

## Dependencies

- Device Mapper core supplies mapped-device creation/destruction, table construction and swapping, target lookup, suspend/resume, event numbers, deferred remove, queue setup, stats messages, global event queues, uevents, and IMA/audit measurement hooks.
- Linux kernel infrastructure includes misc devices, file operations, compat ioctls, poll wait queues, rbtrees, `uaccess`, `kvmalloc`, `nospec` array indexing, capabilities, and block device geometry types.
- UAPI structures and command numbers come from `<linux/dm-ioctl.h>`.
- Target-specific behavior is accessed through `target_type` callbacks for status and messages.

## Integration Points

- Userspace tools such as `dmsetup`, LVM, cryptsetup, and initramfs code use this control device to create devices, load tables, suspend/resume, query status, wait for events, and send target messages.
- DM targets integrate indirectly through table parsing (`dm_table_add_target()`), status callbacks, message callbacks, target versions, and immutable target type checks.
- Event integration is two-level: per-device events drive `DM_DEV_WAIT`, while selected commands call `dm_issue_global_event()` so `poll()` on the control device wakes.
- `dm_copy_name_and_uuid()` lets other kernel DM code retrieve registry names and UUIDs from a `mapped_device`.
- IMA measurement calls record device create/load/resume/rename/remove/clear state for attestation.

## Risks

- This is a privileged userspace ABI boundary. `copy_params()`, string termination checks, `data_size` bounds, target-spec alignment, and buffer-full handling are critical to avoid overreads, overwrites, and TOCTOU issues.
- Registry locking is subtle. The code mixes `_hash_lock`, `dm_hash_cells_mutex`, mapped-device references, and SRCU live-table references; wrong ordering can deadlock with table destruction or expose freed hash cells.
- Table load/resume error unwinds must either restore `hc->new_map` or destroy the new table exactly once.
- `dm_hash_remove_all()` intentionally drops and reacquires locks while destroying devices; new or dependent devices can change iteration behavior.
- User-visible result buffers are variable-length and aligned manually, so any structure-size or alignment change must preserve ABI layout.
- Target messages are parsed from user strings and may return output in the same result buffer; both target and DM-core message handlers must respect `maxlen`.

## Test/Build Signals

- Build signal: the misc device must register with `MAPPER_CTRL_MINOR`, and the ioctl table command ordering must match UAPI command numbers.
- ABI tests should cover version negotiation, unknown commands, invalid permissions, short/oversized `data_size`, unterminated strings, duplicate names/UUIDs, UUID-vs-name lookup exclusivity, and buffer-full flags.
- Lifecycle tests should exercise create, table load, suspend, resume, status, deps, rename, deferred remove, remove-all, and early-boot create paths.
- Table parsing tests should include malformed `dm_target_spec.next`, bad alignment, missing NUL terminators, zero target counts, immutable target replacement, and queue-mode mismatch.
- Runtime signals include global poll wakeups, uevent flags, `DM_BUFFER_FULL_FLAG`, `DM_INACTIVE_PRESENT_FLAG`, IMA measurements, and target status/message callback results.
