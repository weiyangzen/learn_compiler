# Research: sources/linux/drivers/gpu/drm/xe/xe_wait_user_fence.c

## Purpose
`xe_wait_user_fence.c` implements the user-fence wait ioctl. It waits until a 64-bit userspace memory location satisfies a masked comparison, with optional absolute timeout and optional exec-queue reset monitoring.

## Important APIs/data structures
- Public entry point is `xe_wait_user_fence_ioctl()`.
- `do_compare()` copies a 64-bit value from userspace and evaluates EQ, NEQ, GT, GTE, LT, or LTE against masked expected value.
- `to_jiffies_timeout()` converts the uAPI nanosecond or absolute timeout into jiffies and updates negative infinite waits.
- Valid flags are restricted to `DRM_XE_UFENCE_WAIT_FLAG_ABSTIME`; max op is `DRM_XE_UFENCE_WAIT_OP_LTE`.

## Control flow
- The ioctl validates extensions, padding, reserved fields, flags, op, and 8-byte address alignment.
- If an exec queue id is provided, it looks up the queue and later checks reset status while waiting.
- It converts timeout, adds a wait entry to `xe->ufence_wq`, repeatedly compares the userspace value, handles signals, queue reset, timeout, and wakeups via `wait_woken()`.
- On timeout, it flushes `xe->ordered_wq` once for LNL-related delayed work before doing a final compare.
- For relative waits, it subtracts elapsed time from `args->timeout` before returning.

## Dependencies
- Uses DRM device/file/utils, Xe device/file conversion, exec queue lookup/reset status, wait queues, user copy helpers, and Xe ioctl debug macros.
- UAPI is `struct drm_xe_wait_user_fence`.

## Integration points
- Supports VM bind/exec user-fence completion workflows where userspace waits on memory written by GPU or driver signaling.
- Optional queue reset monitoring lets waits fail with `-EIO` if the associated exec queue reset occurs.

## Risks
- Userspace address is dereferenced repeatedly; invalid pointers return `-EFAULT`.
- Timeout conversion caps very large finite waits at `MAX_SCHEDULE_TIMEOUT - 1` and treats negative timeout as indefinite.
- Relative timeout is modified in-place; callers rely on remaining-time semantics.
- Correct wakeups depend on other Xe paths waking `xe->ufence_wq`.

## Test/build signals
- Validation paths return `-EINVAL`, missing queue returns `-ENOENT`, signal returns `-ERESTARTSYS`, reset returns `-EIO`, timeout returns `-ETIME`, and successful comparison returns 0.
- Debug log notes when ordered workqueue flush resolves an apparent timeout.
