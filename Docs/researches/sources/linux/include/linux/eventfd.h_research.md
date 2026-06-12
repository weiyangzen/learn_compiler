# Research: sources/linux/include/linux/eventfd.h

## Purpose
Declares the in-kernel eventfd API used for lightweight counter-based event notification between kernel subsystems and file descriptors.

## Important APIs/Data Structures
Defines valid flag masks `EFD_SHARED_FCNTL_FLAGS` and `EFD_FLAGS_SET`. Forward-declares `eventfd_ctx` and `file`. APIs include `eventfd_ctx_put()`, `eventfd_fget()`, `eventfd_ctx_fdget()`, `eventfd_ctx_fileget()`, `eventfd_signal_mask()`, `eventfd_signal()`, wait-queue removal, direct read, and `eventfd_signal_allowed()`.

## Control Flow
Callers obtain an `eventfd_ctx` from a file descriptor or file, signal it with a poll mask, optionally remove waiters/read counters, and put the context. Disabled builds provide ENOSYS/no-op stubs for compatibility.

## Dependencies
Includes wait queues, error-pointer helpers, percpu definitions, scheduler state, and UAPI eventfd definitions.

## Integration Points
Used by AIO, io_uring-style notifications, KVM, vhost, and other subsystems that signal userspace through eventfd.

## Risks
The `current->in_eventfd` guard prevents recursive signaling problems. Disabled-config stubs can make modules compile but not function. Context references must be balanced.

## Test/Build Signals
Signals include `CONFIG_EVENTFD` and !`CONFIG_EVENTFD` builds, eventfd read/write/poll tests, kernel producer notifications, and recursion guard coverage.
