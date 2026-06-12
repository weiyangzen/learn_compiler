# Research: sources/linux/include/uapi/linux/dm-ioctl.h

## Purpose
This header defines the traditional userspace ioctl ABI for the Linux device mapper control device, normally exposed through `/dev/mapper/control`. It describes how userspace creates, removes, renames, suspends, resumes, queries, and loads tables for mapped block devices.

## Important APIs/data structures
The central structure is `struct dm_ioctl`, a variable-length request and response envelope containing the userspace ABI version, total buffer size, payload offset, target count, flags, event number or udev cookie, device number, name, UUID, and trailing payload area. Table content is described by `struct dm_target_spec`, followed immediately by target parameters and padding for alignment. Query results can return `struct dm_target_deps`, `struct dm_name_list`, `struct dm_target_versions`, or `struct dm_target_msg` payloads.

The ioctl command set uses type `DM_IOCTL` (`0xfd`) and includes `DM_VERSION`, `DM_REMOVE_ALL`, `DM_LIST_DEVICES`, `DM_DEV_CREATE`, `DM_DEV_REMOVE`, `DM_DEV_RENAME`, `DM_DEV_SUSPEND`, `DM_DEV_STATUS`, `DM_DEV_WAIT`, `DM_DEV_ARM_POLL`, `DM_TABLE_LOAD`, `DM_TABLE_CLEAR`, `DM_TABLE_DEPS`, `DM_TABLE_STATUS`, `DM_LIST_VERSIONS`, `DM_GET_TARGET_VERSION`, `DM_TARGET_MSG`, `DM_DEV_SET_GEOMETRY`, and block-device `DM_MPATH_PROBE_PATHS`. The ABI version is `4.50.0` with extra string `-ioctl (2025-04-28)`.

## Control flow
Userspace allocates a single buffer, places `struct dm_ioctl` at the start, sets `data_size` and `data_start`, fills identifiers and flags, and issues an `_IOWR` ioctl. Device creation starts suspended and without active or inactive tables. Table loading populates the inactive slot; suspend or resume can then move inactive into active and destroy the previous active table. Status and dependency calls return variable-length records in the same buffer, with `DM_BUFFER_FULL_FLAG` indicating truncation.

## Dependencies
The header includes `linux/types.h` and depends on fixed-width UAPI integer types. It is referenced by `dm-log-userspace.h` for `DM_UUID_LEN`. Its comments explicitly couple the command enum order to the kernel-side device-mapper ioctl dispatch table.

## Integration points
The ABI is consumed by device-mapper tools such as logical volume, crypt, multipath, and target-management utilities. It integrates with block device major/minor numbers through the `dev` field, udev through `event_nr` cookies and `DM_UEVENT_GENERATED_FLAG`, and target-specific parsers through the target type and parameter strings in `dm_target_spec`.

## Risks
The ABI is highly layout-sensitive: all request data is packed into one manually managed buffer with offsets, flexible arrays, and alignment requirements. Incorrect `data_size`, `data_start`, `next`, or padding can produce truncated results or invalid target parsing. Name and UUID lookup semantics differ, because a nonempty UUID takes precedence over the name. Sensitive payloads should set `DM_SECURE_DATA_FLAG`; otherwise buffers may retain keys or similar target data.

## Test/build signals
Compilation should validate that UAPI users can include the header with only standard Linux UAPI dependencies. Runtime smoke tests would issue `DM_VERSION`, compare the returned version fields, then exercise a small create, table load, status, suspend/resume, and remove cycle while checking flags such as `DM_ACTIVE_PRESENT_FLAG`, `DM_INACTIVE_PRESENT_FLAG`, and `DM_BUFFER_FULL_FLAG`.
