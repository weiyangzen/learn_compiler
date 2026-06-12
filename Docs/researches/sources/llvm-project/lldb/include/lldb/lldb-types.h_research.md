# Research: sources/llvm-project/lldb/include/lldb/lldb-types.h

## Purpose
`lldb-types.h` defines host-dependent primitive types and core LLDB scalar aliases used across public and private APIs.

## Important APIs/Data Structures
On Windows it maps `rwlock_t`, `process_t`, `thread_t`, `file_t`, `socket_t`, `thread_arg_t`, `thread_result_t`, `thread_func_t`, and `pipe_t` to Win32-compatible handle and integer types. On non-Windows it maps them to pthread, pid/file-descriptor, socket, and pipe representations. It also defines invalid-handle macros and aliases such as `addr_t`, `user_id_t`, `pid_t`, `tid_t`, `offset_t`, `break_id_t`, `watch_id_t`, `queue_id_t`, `cpu_id_t`, `ScriptObjectPtr`, and callback signatures for logging, command override, and expression cancellation.

## Control Flow
There is no runtime flow. Preprocessor branches select the host type definitions based on `_WIN32`.

## Dependencies
It includes `lldb-enumerations.h`, `lldb-forward.h`, `<cstdint>`, and either `<process.h>` on Windows or `<pthread.h>` elsewhere.

## Integration Points
Every subsystem that passes addresses, process IDs, thread IDs, file handles, callbacks, or opaque script objects depends on this file. It is included by `lldb-public.h` and `lldb-private-types.h`.

## Risks
Host type choices affect ABI and portability. Invalid-handle macros use casts that must remain compatible with the underlying platform typedefs. Changing signedness or width of IDs can break serialization, APIs, and comparisons.

## Test/Build Signals
Cross-platform builds are the main signal. Runtime failures may show up as invalid process/thread/file handle handling, broken callback invocation, or address/offset truncation on 64-bit targets.
