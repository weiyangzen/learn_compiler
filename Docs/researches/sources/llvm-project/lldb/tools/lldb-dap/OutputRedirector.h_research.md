# Research: sources/llvm-project/lldb/tools/lldb-dap/OutputRedirector.h

## Purpose
This header declares `OutputRedirector`, a non-copyable helper for forwarding file-descriptor output to a C++ callback.

## Important APIs/Data Structures
- `RedirectTo(std::FILE *, std::function<void(llvm::StringRef)>)` starts redirection.
- `GetWriteFileDescriptor` exposes the active write descriptor.
- `Stop` ends redirection; the destructor calls it.
- Members track stopped state, active pipe descriptor, original/restoration descriptors, and the forwarding thread.

## Control Flow
The declared lifecycle is construct, start with `RedirectTo`, optionally write through the returned descriptor or overridden file, then stop explicitly or via destructor. Copy and assignment are deleted to avoid double-closing descriptors and double-joining threads.

## Dependencies
It depends on LLVM `StringRef` and `Error`, plus C++ atomic/function/thread. It exposes `std::FILE` in the public API.

## Integration Points
Adapter output plumbing can include this header wherever LLDB or process output needs to be converted into DAP-visible output. The callback type keeps the class independent of the event-sending layer.

## Risks
The class is single-use while active; callers must not call `RedirectTo` twice without stopping. Callback code runs on the forwarding thread, so it must be thread-safe with adapter state. Destruction can block while joining the thread.

## Test/Build Signals
Header compile tests should verify non-copyability and inclusion without platform headers. Behavioral signals are in the `.cpp`: descriptor lifecycle, callback invocation, and restoration.
