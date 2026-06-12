# Research: sources/llvm-project/lldb/unittests/Platform/PlatformTest.cpp

## Purpose
This file tests generic LLDB platform selection and, in assert builds, safe-path script auto-loading. It uses small fake POSIX platform classes plus filesystem-backed script discovery cases.

## Important APIs and Data Structures
Important classes are `TestPlatform`, `PlatformArm`, `PlatformIntel`, `PlatformThumb`, `PlatformList`, and `PlatformLocateSafePathTest`. APIs include `PlatformList::GetOrCreate`, `PlatformList::Create`, `Platform::SetHostPlatform`, `Platform::LocateExecutableScriptingResourcesFromSafePaths`, `TestingProperties::AppendSafeAutoLoadPaths`, and target auto-load settings.

## Control Flow
Initial tests set host/selected platforms and verify matching priority across host, selected, and plugin candidates. Assert-build tests create temporary module/script directories under configured safe paths, then check matching, nonmatching, nested, relative-path, special-character, keyword, and per-module auto-load behavior.

## Dependencies
Dependencies include POSIX platform support, debugger/target APIs, mock Python script interpreter utilities, LLDB testing properties, LLVM filesystem helpers, and GoogleTest.

## Integration Points
The file exercises platform factory selection and the generic safe-path script discovery path that complements Darwin dSYM discovery.

## Risks
Safe-path tests are disabled in release builds by `#ifndef NDEBUG`. They are sensitive to exact diagnostic strings, plugin registration, and temporary filesystem behavior.

## Test/Build Signals
Passing signals correct platform selection priority and correct safe-path script discovery, sanitization, warnings, and auto-load style propagation in assert builds.
