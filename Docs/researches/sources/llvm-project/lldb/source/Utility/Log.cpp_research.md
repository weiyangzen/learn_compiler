# Research: sources/llvm-project/lldb/source/Utility/Log.cpp

## Purpose
`Log.cpp` implements LLDB's generic logging framework. It manages log channels, category masks/options, message formatting, headers, handlers, rotating buffers, callbacks, teeing, and process-wide error-log access.

## Important APIs/data structures
Key types are `Log`, `Log::Channel`, `LogHandler`, `StreamLogHandler`, `CallbackLogHandler`, `RotatingLogHandler`, and `TeeLogHandler`. Important APIs include `ForEachCategory`, `ListCategories`, `GetFlags`, `Enable`, `Disable`, `Dump`, `PutString`, `Printf`, `Formatf`, `Verbose`, channel `Register`/`Unregister`, `EnableLogChannel`, `DisableLogChannel`, `DumpLogChannel`, `ListChannelCategories`, `DisableAllLogChannels`, `ListChannels`, `WriteHeader`, `WriteMessage`, and `SetLLDBErrorLog`/`GetLLDBErrorLog`.

## Control flow
Channels are stored in a managed static map. Enabling a channel resolves category names to a mask and installs a shared handler/options. Message emission formats optional headers with timestamps, pid/tid, file/function, sequence/thread names, and then delegates to the handler. Handlers write to file descriptors, callbacks, a ring buffer, or two handlers in sequence.

## Dependencies
The file depends on `Log.h`, `VASPrintf.h`, LLVM small strings, casts, chrono, managed statics, path, signals, threading, raw streams, and platform process IDs.

## Integration points
`LLDBLog.cpp` registers the built-in channel through this framework, while many LLDB components use `LLDB_LOG` and `GetLog`. Diagnostics can consume a `RotatingLogHandler`; command-line log enable/disable commands operate through the channel APIs.

## Risks
Logging is cross-cutting and must be thread-safe with low disabled overhead. Handler lifetime and file-descriptor ownership are important. Header formatting can expose platform-specific differences. Channel map access must stay synchronized with registration and shutdown.

## Test/build signals
`Log.cpp` is built into `lldbUtility`. Useful tests cover category parsing, unknown category errors, enable/disable masks, rotating buffer ordering, callback handlers, tee handlers, header options, and channel registration lifecycle.
