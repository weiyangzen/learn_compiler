# Research: sources/linux/include/linux/dnotify.h

## Purpose
This header defines legacy directory notification state and entry points for `fcntl()`-based dnotify.

## Important APIs/data structures
- `struct dnotify_struct` tracks notification list linkage, event mask, file descriptor, file pointer, and owner.
- `DNOTIFY_ALL_EVENTS` combines filesystem event masks for delete, modify, access, attribute, create, rename, and move events.
- `dnotify_flush()` and `fcntl_dirnotify()` are available when `CONFIG_DNOTIFY` is enabled.

## Control flow
When enabled, `fcntl_dirnotify()` installs or updates notification state on a directory file, and `dnotify_flush()` removes notifications for an owner during file cleanup. When disabled, `dnotify_flush()` is a no-op and `fcntl_dirnotify()` returns `-EINVAL`.

## Dependencies
The header depends on `linux/fs.h` for file objects, `fl_owner_t`, and filesystem event masks. The public API is gated by `__KERNEL__` and `CONFIG_DNOTIFY`.

## Integration points
It integrates with VFS file ownership and event notification paths for legacy users that predate inotify/fanotify.

## Risks
Dnotify is legacy and fd/owner based, so correctness depends on flush behavior during file close and owner changes. Disabled builds produce hard `-EINVAL`, so users must tolerate unavailable functionality.

## Test/build signals
Build coverage toggles `CONFIG_DNOTIFY`. Runtime signals are successful `fcntl()` directory notification setup, event delivery for the masks in `DNOTIFY_ALL_EVENTS`, and cleanup during close/flush.
