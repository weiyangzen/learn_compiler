# Research: sources/llvm-project/lldb/include/lldb/Utility/Log.h

## Purpose
`Log.h` implements LLDB's generic logging framework. It defines log handlers, category channels, enable/disable/list operations, formatted message emission, and global error-log hooks.

## Important APIs/Data Structures
Handlers derive from `LogHandler` and include `StreamLogHandler`, `CallbackLogHandler`, `RotatingLogHandler`, and `TeeLogHandler`. `Log` defines `MaskType`, `ChannelFlag`, `Category`, `Channel`, channel registry operations, log enabling/disabling/dumping/listing, message APIs (`PutCString`, `PutString`, `Format`, `FormatError`, `Formatf`, `Printf`, `Verbose`), options, and handler/mask state. `LogChannelFor<Cat>`, `GetLog`, `SetLLDBErrorLog`, and `GetLLDBErrorLog` provide typed category access and global error logging.

## Control Flow
Channels are registered with category metadata. Enabling a channel associates a handler, mask, and options with the channel's `Log` object. `GetLog(mask)` returns a log only when requested mask bits are active. Emission formats headers and payloads, then writes through the current handler. Disabling clears selected masks or handlers.

## Dependencies
The header depends on `Flags`, LLDB defines, LLVM `ArrayRef`, `STLExtras`, `StringMap`, `StringRef`, `Error`, `FormatVariadic`, `ManagedStatic`, and `RWMutex`, plus standard atomic, cstdarg, cstdint, memory, mutex, string, and type_traits.

## Integration Points
`LLDBLog.h` registers LLDB's built-in categories through this framework. Diagnostics, instrumentation, event payloads, and subsystem-specific logs use `GetLog` and handlers for output. Rotating and tee handlers support diagnostics capture and multi-sink logging.

## Risks
Concurrent enable/disable and emission require correct atomic and RWMutex use. Category masks must match enum underlying types. Format APIs include printf-style paths where mismatched format arguments are hazardous despite attributes. Logging must avoid expensive work when disabled.

## Test/Build Signals
Tests should cover channel registration, category parsing, enable/disable masks, handler emission, rotating dump order, tee behavior, verbose/options flags, and `GetLog` disabled fast paths. Build failures are broad because logging is heavily included.
