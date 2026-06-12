# Research: sources/linux/arch/x86/kernel/cpu/mce/dev-mcelog.c

## Purpose
This file implements the legacy `/dev/mcelog` userspace interface. It buffers decoded `struct mce` records, supports blocking/polling reads, can trigger a userspace helper, exposes ioctl metadata, replays previous-boot APEI ERST records, and provides a notifier chain for software injection.

## Important APIs/data structures
- `dev_mce_log()`: notifier callback that copies incoming MCEs into the ring-style log buffer.
- `struct mce_log_buffer *mcelog`: in-memory record buffer shared with userspace.
- Character-device operations: `mce_chrdev_read()`, `mce_chrdev_write()`, `mce_chrdev_poll()`, `mce_chrdev_ioctl()`.
- Injection notifier chain: `mce_register_injector_chain()`, `mce_unregister_injector_chain()`.
- Sysfs attribute `trigger`: stores an optional userspace helper path.

## Control flow
At device init, `dev_mcelog_init_device()` allocates a flexible array log buffer sized from the CPU count, registers the `miscdevice`, and subscribes `dev_mce_log()` to the MCE decoder chain. On each logged record, the notifier skips CEC-handled entries, appends the `struct mce` into `mcelog` under a mutex, marks overflow if full, and wakes pollers. Non-AMD systems also set `MCE_HANDLED_MCELOG` on the source record.

Reads first drain persistent APEI ERST records via `__mce_read_apei()` until exhausted, then require a full-buffer read size and copy out all buffered in-memory entries before clearing them. Poll returns readable if either the in-memory buffer or pending APEI records have data. Writes are admin-only, require MCE/MCA support, validate target CPU, delay briefly, and then notify the injector chain so `inject.c` can raise the requested error.

## Dependencies
- MCE notifier chain and internal helpers from `internal.h`.
- Miscdevice, poll, userspace copy, and call_usermodehelper infrastructure.
- Optional APEI persistence helpers for previous-boot record replay.

## Integration points
- Consumes the generic MCE decoder chain.
- Exposes `/dev/mcelog` and the machinecheck `trigger` sysfs knob for legacy userspace tooling.
- Feeds the injection workflow by exporting the injector notifier chain used by `inject.c`.

## Risks
- The interface is legacy and buffer-oriented; full reads are required, so tooling assumptions are rigid.
- Overflow drops new entries intentionally, favoring older records; that can hide the most recent failures during storms.
- Injection writes can still interact with real MSR state in some cases, so the path is privileged and carefully gated.

## Test/build signals
- Build signals: compiled only with `CONFIG_X86_MCELOG_LEGACY`.
- Runtime signals: presence of `/dev/mcelog`, readable APEI-carried previous-boot records, poll wakeups, and successful injection writes routed to the injector chain.
