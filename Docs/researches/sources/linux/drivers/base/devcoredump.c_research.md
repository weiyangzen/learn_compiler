# Research: sources/linux/drivers/base/devcoredump.c

## Purpose
`devcoredump.c` implements the generic device coredump facility exposed through `/sys/class/devcoredump`. It lets failing devices publish crash data through a managed class device, then removes that data on timeout, explicit disable, or module/device teardown.

## Important APIs/Data Structures
`struct devcd_entry` is the core object: it embeds the class device, dump data pointer/length, read/free callbacks, lifetime mutex, delayed deletion work, owner module, and a pointer to the failing device. Exported APIs are `dev_coredumpv()`, `dev_coredumpm_timeout()`, `dev_coredumpsg()`, and `dev_coredump_put()`. Sysfs is built from the `data` binary attribute and the class-level `disabled` attribute.

## Control Flow
`dev_coredumpm_timeout()` first rejects creation when globally disabled or when a dump already exists for the same failing device. It pins the module, allocates `devcd_entry`, arms delayed deletion before `device_add()`, publishes back-links between the devcoredump device and the failing device, then emits a `KOBJ_ADD` uevent. Reads route through the caller-provided read callback. Writes to `data` force immediate delayed work execution. `devcd_free()` and `devcd_del()` coordinate with the mutex and `deleted` flag so destruction only runs once.

## Dependencies
The implementation depends on the class/device core, sysfs binary attributes, delayed work, scatterlist helpers via `_devcd_free_sgtable()` and `sg_pcopy_to_buffer()`, vmalloc-backed buffers, and module reference counting.

## Integration Points
Drivers call the exported `dev_coredump*` helpers after device failure and provide either vmalloc, sg-table, or custom read/free callbacks. `dd.c` can expose a per-device `coredump` write-only attribute when a driver supplies `->coredump`. User space interacts through `/sys/class/devcoredump/devcd*/data` and can permanently disable the subsystem by writing `1` to `/sys/class/devcoredump/disabled`.

## Risks
The file is built around several explicit race mitigations: deletion versus creation, deletion versus sysfs writes, and class-wide disable versus per-entry timeout work. If those assumptions regress, use-after-free around `device_del()/put_device()` becomes likely. The global `disabled` knob is intentionally one-way, which is operationally significant for test environments.

## Test/Build Signals
Initialization is via `__initcall(devcoredump_init)` and teardown via `__exitcall(devcoredump_exit)`. Runtime signals include creation of `devcd*` devices, `devcoredump` and `failing_device` symlinks, timeout-driven disappearance, and class-wide disable behavior. The subsystem is only useful when `CONFIG_DEV_COREDUMP` is enabled and when callers provide valid lifetime-managed dump buffers.
