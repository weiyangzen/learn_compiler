# Research: sources/llvm-project/lldb/unittests/Utility/ProcessInfoTest.cpp

## Purpose
Checks the basic `ProcessInfo` constructor stores name, architecture, and process ID.

## Important APIs/Data Structures
Uses `ProcessInfo`, `ArchSpec`, `GetName`, `GetArchitecture`, and `GetProcessID`.

## Control Flow
Constructs `ProcessInfo("foo", ArchSpec("x86_64-pc-linux"), 47)` and verifies each getter returns the supplied value.

## Dependencies
Depends on `lldb/Utility/ProcessInfo.h`, `ArchSpec` through that API, and GTest.

## Integration Points
`ProcessInfo` is used in process discovery, launch/attach metadata, and platform process lists.

## Risks
This is narrow constructor coverage only. It assumes `ArchSpec` equality is already covered by other tests.

## Test/Build Signals
Part of `UtilityTests`; failure indicates constructor/getter storage changed.
