# Research: sources/llvm-project/lldb/source/Host/common/HostNativeThreadBase.cpp

## Purpose
`HostNativeThreadBase.cpp` implements common storage and helper behavior for platform-native host thread wrappers. It abstracts the raw thread handle and the result value shared by platform-specific join/cancel implementations.

## Important APIs and Data Structures
`HostNativeThreadBase` stores `m_thread` and `m_result`. Methods include `GetSystemHandle`, `GetResult`, `IsJoinable`, `Reset`, `EqualsThread`, `Release`, and static `ThreadCreateTrampoline`.

## Control Flow
Construction stores the native thread handle. `IsJoinable` checks the handle against `LLDB_INVALID_HOST_THREAD`. `Reset` and `Release` invalidate the handle and clear the result, with `Release` returning ownership of the raw handle. `ThreadCreateTrampoline` takes a heap-allocated `ThreadLauncher::HostThreadCreateInfo`, installs the requested LLVM thread name, logs creation, and calls the stored thread function.

## Dependencies
The implementation depends on `HostNativeThreadBase.h`, `HostInfo`, `ThreadLauncher`, LLDB thread logging, and LLVM thread naming support.

## Integration Points
`ThreadLauncher` uses the trampoline to normalize thread startup across platforms. `HostThread` owns a platform-specific `HostNativeThread` that derives from this base and exposes the common methods to higher-level LLDB code.

## Risks
The trampoline assumes ownership of the opaque argument and deletes it through `unique_ptr`; callers must allocate it correctly. Raw thread handle validity is purely sentinel-based, so platform wrappers must keep sentinel definitions correct. The base does not join or cancel; platform subclasses must implement lifecycle behavior.

## Test/Build Signals
Tests should cover launching through `ThreadLauncher`, name assignment where observable, result propagation, handle release/reset, joinability transitions, and equality by raw handle. Build depends on platform thread typedefs and LLVM threading support.
