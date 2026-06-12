# Research: sources/linux/include/linux/fanotify.h

## Purpose
This header defines kernel-side fanotify flag sets, event classes, permission-event masks, and response validation masks.

## Important APIs/Data Structures
Important macros include `FAN_GROUP_FLAG`, `FANOTIFY_ADMIN_INIT_FLAGS`, `FANOTIFY_USER_INIT_FLAGS`, `FANOTIFY_MARK_FLAGS`, `FANOTIFY_EVENTS`, `FANOTIFY_PERM_EVENTS`, `FANOTIFY_OUTGOING_EVENTS`, and `FANOTIFY_RESPONSE_VALID_MASK`.

## Control Flow
The header has no functions, but its masks drive fanotify initialization, mark validation, event filtering, and userspace permission-response validation.

## Dependencies
It includes `linux/sysctl.h` and `uapi/linux/fanotify.h`. The uapi header provides the stable event, init, mark, and response bits.

## Integration Points
Fanotify core code uses these masks at syscall boundaries and while translating fsnotify events into fanotify records.

## Risks
The comments warn not to extend old `FAN_ALL_*` uapi constants internally. Incorrect mask updates can broaden unprivileged access, allow invalid responses, or break old user programs.

## Test/Build Signals
Build coverage comes from fsnotify/fanotify code. Runtime signals include fanotify init/mark syscall tests, permission-event response tests, and unprivileged fanotify restriction tests.
