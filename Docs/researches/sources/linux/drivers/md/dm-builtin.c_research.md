# Research: sources/linux/drivers/md/dm-builtin.c

## Purpose
`dm-builtin.c` provides `dm_kobject_release`, a Device Mapper kobject release helper that is compiled into the kernel rather than placed in the unloadable dm module. Its purpose is to avoid executing release code from an unloaded module when the final kobject reference is dropped by unrelated kernel code after dm teardown has begun.

## Important APIs and Data Structures
The only exported API is `dm_kobject_release(struct kobject *kobj)`. It calls `complete(dm_get_completion_from_kobject(kobj))`, using the completion associated with the kobject. The file relies on `dm-core.h` for `dm_get_completion_from_kobject` and on the kernel kobject/completion model.

## Control Flow
When the last kobject reference is dropped, the kobject core invokes `dm_kobject_release`. The function finds the completion embedded or associated with the dm kobject and completes it. The detailed comment explains the race this avoids: if the release method lived in the dm module, `dm_sysfs_exit` could resume and the module could unload before the release method returns.

## Dependencies
The file includes only `dm-core.h`. It depends on kobject release semantics and kernel completions, but contains no policy, metadata, or I/O logic.

## Integration Points
The integration point is Device Mapper sysfs/kobject teardown. Code that waits for dm kobject release can sleep on the completion and rely on this built-in helper to run even if the dm module itself is being unloaded.

## Risks
This function is intentionally tiny, so risk is mostly architectural. Moving it back into an unloadable module would reintroduce the documented unload race. Incorrect `dm_get_completion_from_kobject` behavior would cause the waiter to miss completion or complete the wrong object.

## Test and Build Signals
Build signals are that the helper is linked into the built-in kernel object set and `EXPORT_SYMBOL(dm_kobject_release)` resolves for dm code. Runtime signals are successful dm sysfs teardown under delayed external kobject references and absence of use-after-free or module text execution after dm module unload.
