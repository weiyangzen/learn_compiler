# Research: sources/linux/drivers/cxl/core/memdev.c

## Purpose
This file owns the CXL memdev device object exposed to the kernel and userspace. It creates `/dev/cxl/...` character devices, defines sysfs attributes, routes mailbox IOCTLs, manages firmware-upload plumbing, exposes poison injection/clear helpers, and coordinates managed memdev registration and teardown.

## Important APIs and Data Structures
`struct cxl_memdev` is the central object manipulated here, with `cdev`, sysfs-facing `struct device`, `cxlds` pointer, endpoint pointer, and deferred detach work.

`cxl_memdev_rwsem` protects the `cxlmd->cxlds` pointer against concurrent IOCTL use and shutdown.

Key exported functions are `_devm_cxl_dev_state_create()`, `__devm_cxl_add_memdev()`, `cxl_trigger_poison_list()`, `cxl_inject_poison()`, `cxl_clear_poison()`, `cxl_memdev_update_perf()`, `set_exclusive_cxl_commands()`, `clear_exclusive_cxl_commands()`, `devm_cxl_setup_fw_upload()`, and `devm_cxl_sanitize_setup_notifier()`.

## Control Flow
Memdev creation starts with `_devm_cxl_dev_state_create()`, which allocates and partially initializes a device-state object. `__devm_cxl_add_memdev()` then allocates a `cxl_memdev`, names it `mem%d`, publishes the char device and device object via `cxlmd_add()`, and sets up managed autoremove.

Userspace command flow enters through the char-device file operations. `cxl_memdev_open()` grabs a device reference, `cxl_memdev_ioctl()` checks that the memdev still has a live CLASSMEM device state under `cxl_memdev_rwsem`, and then forwards query/send requests into `mbox.c`.

Sysfs is organized into base, `ram`, `pmem`, and `security` attribute groups. Visibility helpers suppress unsupported attributes, for example NUMA attributes when NUMA is disabled or QoS/security nodes when the relevant capability bits are not present.

Poison helpers follow topology-sensitive paths. `cxl_trigger_poison_list()` chooses between whole-memdev poison collection and endpoint/region-based poison collection based on whether any endpoint decoders are committed. Injection and clear helpers validate DPA membership and alignment, send the mailbox command, and emit poison trace records.

Firmware upload is implemented through the generic firmware upload framework. `devm_cxl_setup_fw_upload()` registers the upload interface when GET FW INFO is supported. The ops sequence is `cxl_fw_prepare()` -> repeated `cxl_fw_write()` slices -> `cxl_fw_poll_complete()` / `cxl_fw_cancel()` -> `cxl_fw_cleanup()`. Writes select INITIATE/CONTINUE/END/FULL transfer actions and then activate the next slot after the final slice.

Teardown is defensive. `cxl_memdev_unregister()` removes the char device, nulls `cxlds` under the rwsem, and drops the device reference. `detach_memdev()` optionally detaches the parent driver rather than just the memdev driver if the creator indicated that parent-level teardown is required.

## Dependencies
This file depends directly on `mbox.c` for IOCTL command handling, mailbox-backed poison operations, sanitize commands, firmware info/activation helpers, and command enable state.

It depends on `hdm.c` for DPA resource bounds, region and DPA locking, and committed-decoder queries used in poison and sanitize logic.

It also depends on the optional MCE registration interface from `mce.h` / `mce.c`.

Kernel subsystem dependencies include character devices, sysfs attribute groups, firmware upload, IDA allocation, workqueues, and device-managed cleanup.

## Integration Points
The memdev object created here is the anchor that other CXL core files hang off of: `features.c` and `edac.c` both consume `cxlmd->cxlds`, and `pmem.c` later binds LIBNVDIMM bridge devices below the memdev.

`set_exclusive_cxl_commands()` and `clear_exclusive_cxl_commands()` provide synchronization points for kernel subsystems that need to reserve mailbox commands away from userspace.

`devm_cxl_sanitize_setup_notifier()` links the sanitize status polling machinery back to the memdev sysfs `security/state` node.

## Risks
The char device can briefly become visible before later setup fails. `cxlmd_add()` and shutdown handling account for that, but this remains a race-sensitive area.

Firmware upload cancellation is cooperative. If the device does not honor abort semantics cleanly, the framework can report cancellation while the device remains in an awkward transfer state.

Poison injection and clear are debug-focused and guarded by `CONFIG_DEBUG_FS`, but when enabled they are powerful destructive operations tied to DPA/resource validation correctness.

The security sysfs state path inspects sanitize activity under the mailbox mutex and then separately reads cached state bits, so the reported state is only as fresh as the surrounding mailbox/security update paths keep it.

## Test and Build Signals
There are no tests in this file.

Build/runtime signals include creation of the `cxl` char-device major, appearance of sysfs groups such as `ram`, `pmem`, and `security`, firmware-upload registration, and debug/error logs for firmware transfer, poison operations, and memdev attachment failures.
