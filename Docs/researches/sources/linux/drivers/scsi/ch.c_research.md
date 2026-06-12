# Research: sources/linux/drivers/scsi/ch.c

## Purpose

`ch.c` implements the SCSI media changer character-device driver. It binds to SCSI devices of type `TYPE_MEDIUM_CHANGER`, exposes `/dev` character-device operations on major `SCSI_CHANGER_MAJOR`, discovers changer element layout, and translates changer ioctls into SCSI commands such as Move Medium, Exchange Medium, Read Element Status, Send Volume Tag, and Initialize Element Status.

## Important APIs and Data Structures

- `scsi_changer` is the per-device state object. It contains a kref, minor number, display name, `struct scsi_device`, data-transfer-element device pointers, element first/count arrays, volume-tag support flag, and a mutex.
- `ch_index_idr` maps character-device minors to `scsi_changer` objects; `ch_index_lock` protects IDR operations.
- Module parameters control behavior: `init`, `timeout_move`, `timeout_init`, `verbose`, `debug`, `dt_id[]`, `dt_lun[]`, `vendor_firsts[]`, and `vendor_counts[]`.
- `ch_do_scsi()` is the central command executor, using `scsi_execute_cmd()` with timeout and sense handling.
- Ioctl structures from `<linux/chio.h>` define the userspace ABI for `CHIOGPARAMS`, `CHIOGVPARAMS`, `CHIOPOSITION`, `CHIOMOVE`, `CHIOEXCHANGE`, `CHIOGSTATUS`, `CHIOGELEM`, `CHIOINITELEM`, and `CHIOSVOLTAG`.
- `ch_template` is the SCSI driver binding; `changer_fops` is the character-device interface.

## Control Flow

Module initialization registers a sysfs class named `"scsi_changer"`, registers the character major, and registers the SCSI driver. `ch_probe()` filters for `TYPE_MEDIUM_CHANGER`, allocates `scsi_changer`, reserves a minor through the IDR, takes a SCSI device reference, creates a class device, reads element configuration, optionally initializes element status, stores driver data, and logs attachment.

Configuration discovery uses `ch_readconfig()`. It issues MODE SENSE for the element address assignment page, decodes first addresses and counts for medium transport, storage, import/export, and data-transfer elements, overlays optional vendor-specific element ranges from module parameters, allocates a data-transfer lookup array, and attempts to associate changer data-transfer elements with real `scsi_device` objects via configured IDs/LUNs or Read Element Status contents.

Character open looks up the minor under the IDR lock, takes a kref if alive, then takes a SCSI device reference. Release drops the device reference and kref. Remove deletes the IDR entry, destroys the class device, drops the probe-held device reference, and drops the initial kref.

`ch_ioctl()` first asks `scsi_ioctl_block_when_processing_errors()` whether the command can proceed during SCSI error recovery. It then dispatches changer ioctls: parameter queries copy cached counts to userspace; move/position/exchange validate element type/unit ranges then issue the matching SCSI command; status queries perform Read Element Status; volume-tag operations sanitize the tag and issue Send Volume Tag; unrecognized ioctls fall through to generic `scsi_ioctl()`.

## Dependencies

- SCSI core and SCSI ioctl/error APIs provide device binding, command execution, error-recovery gating, sense decoding, and generic ioctl fallback.
- The changer userspace ABI comes from `<linux/chio.h>`.
- Character-device infrastructure provides major registration and `file_operations`.
- IDR, kref, mutex, class-device, user-copy, and compat-pointer helpers provide lifetime and userspace ABI support.

## Integration Points

- The driver binds through the SCSI device model using `MODULE_ALIAS_SCSI_DEVICE(TYPE_MEDIUM_CHANGER)` and `scsi_register_driver()`.
- Userspace interacts through the character device created as `"s%s"` with names like `sch0` and through the fixed SCSI changer major.
- SCSI changer operations integrate with attached tape or data-transfer elements by resolving element-reported IDs/LUNs with `scsi_device_lookup()`.
- Generic SCSI ioctls remain available via the default path in `ch_ioctl()`.

## Risks

- The ioctl ABI is old and exposes many direct user-copy paths; every path must preserve range checks and copy error handling.
- `ch_gstatus()` calls `ch_read_element_status()` twice per element and uses `put_user()` without checking its return, so changes should be careful around status reporting semantics.
- Element descriptor offsets are decoded from raw buffers with fixed indices; device quirks or short/changed descriptors can produce incorrect interpretation.
- Volume-tag support is optimistic and disabled after a command failure, which can mask transient errors as lack of feature support.
- Lifetime is shared between SCSI probe/remove, character open/release, SCSI device references, and krefs; remove/open races are controlled by IDR lock plus kref and must not be weakened.
- The `ch_err[]` sense-to-errno table has a comment warning assignments may not be standard-verified.

## Test and Build Signals

- Build requires SCSI core, SCSI device driver support, char-device support, and the changer ioctl definitions.
- Runtime smoke tests include module init registering the class/major/driver, probe attaching only medium changer devices, class device creation, and successful `CHIOGPARAMS`.
- Functional tests should cover MODE SENSE layout discovery, optional initialization, Move Medium, Exchange Medium, Position to Element, Read Element Status, volume-tag set/clear, compat `CHIOGSTATUS32`, error-recovery blocking, and generic SCSI ioctl fallback.
- Removal tests should keep a character device open across SCSI remove to validate reference and kref behavior.
