# Research: sources/linux/include/linux/vt.h

## Purpose
This header wraps UAPI virtual terminal definitions and declares kernel-side VT event constants plus the kernel-message redirection hook.

## Important APIs/data structures
- Event constants `VT_ALLOCATE`, `VT_DEALLOCATE`, `VT_WRITE`, `VT_UPDATE`, and `VT_PREWRITE` describe virtual terminal lifecycle and output notifications.
- `vt_kmsg_redirect(int new)` changes kernel message redirection when `CONFIG_VT_CONSOLE` is enabled; otherwise it is a stub returning zero.

## Control flow
VT code posts or consumes the defined event IDs when consoles are allocated, deallocated, updated, or written. Console configurations that support VT console redirection call `vt_kmsg_redirect()` to alter where kernel messages are shown.

## Dependencies
The header includes `uapi/linux/vt.h` for user-visible VT definitions and depends on `CONFIG_VT_CONSOLE` to decide whether the redirect function exists.

## Integration points
Console, VT notifier, and terminal management code include this header to share event IDs. It is also included by `vt_kern.h` for broader VT internals.

## Risks
In non-VT-console builds, `vt_kmsg_redirect()` silently does nothing; callers must not rely on redirection side effects. Event constants are simple integers and must stay consistent with notifier consumers.

## Test/build signals
Build with `CONFIG_VT_CONSOLE` enabled and disabled. Runtime signals include VT allocation/deallocation notification and kernel-message redirection behavior on systems with virtual consoles.
