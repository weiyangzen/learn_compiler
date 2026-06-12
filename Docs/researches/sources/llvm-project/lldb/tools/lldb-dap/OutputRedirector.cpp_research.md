# Research: sources/llvm-project/lldb/tools/lldb-dap/OutputRedirector.cpp

## Purpose
This file implements `OutputRedirector`, a small pipe-backed forwarding utility that redirects a file descriptor or exposes a write descriptor and invokes a callback with written output on a background thread.

## Important APIs/Data Structures
- `OutputRedirector::RedirectTo` creates the pipe, optionally overrides a `FILE *` descriptor, and starts the forwarding thread.
- `GetWriteFileDescriptor` returns the writable pipe end.
- `Stop` shuts down forwarding, wakes the read thread, closes descriptors, joins the thread, and restores an overridden descriptor.
- `kCloseSentinel` is a NUL byte used to wake the reader during stop.

## Control Flow
`RedirectTo` asserts that no redirect is active, creates a platform pipe, stores the write end, optionally duplicates and replaces a provided file descriptor, then launches a thread that reads chunks and passes non-empty data to the callback. `Stop` marks the redirector stopped, writes the close sentinel to wake `read`, closes the write descriptor, joins the thread, and restores any overridden original descriptor.

## Dependencies
The file depends on `OutputRedirector.h`, `DAP.h`, LLVM string/error utilities, C descriptor APIs, and platform headers for POSIX or Windows pipe handling.

## Integration Points
The utility is used by the adapter to capture or redirect LLDB/process output streams into DAP output events or other callbacks. The writable descriptor can also be handed to code that needs a raw file descriptor.

## Risks
Descriptor ownership is delicate: `dup2` failures after pipe creation can leak or leave partially initialized state. The thread captures the callback by value and assumes it remains safe to call until stop. The code uses POSIX-style `read`, `write`, `close`, and `dup2`; Windows support depends on compatibility of included functions and descriptor modes.

## Test/Build Signals
Tests should cover callback delivery, stopping while blocked in read, stdout/stderr descriptor override and restoration, `GetWriteFileDescriptor` before/after redirect, and repeated construction/destruction. Build signals include platform-specific pipe and descriptor APIs.
