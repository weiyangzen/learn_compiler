# Research: sources/llvm-project/lldb/unittests/Platform/PlatformDarwinTest.cpp

## Purpose
This large unit-test file validates Darwin platform parsing and script auto-load discovery from dSYM bundles. It focuses on module-name normalization, Python keyword/special-character handling, warning text, target auto-load settings, and safe SDK auto-load paths.

## Important APIs and Data Structures
Important APIs include `PlatformDarwin::ParseVersionBuildDir`, `PlatformDarwin::LocateExecutableScriptingResourcesFromDSYM`, `PlatformDarwin::GetSafeAutoLoadPaths`, `Target::SetLoadScriptFromSymbolFile`, and `Target::SetAutoLoadScriptsForModule`. The fixture uses `Debugger`, `Target`, `PlatformRemoteMacOSX`, `FileSpec`, `StreamString`, temporary directories, and `MockScriptInterpreterPython`.

## Control Flow
The fixture initializes debugger/platform state and creates a temporary `.dSYM/Contents/Resources/{DWARF,Python}` layout. Each test creates dummy module and script files, invokes Darwin resource discovery, and checks returned file specs plus warnings. Parameterized tests cover special-character replacement.

## Dependencies
Dependencies include MacOSX/Darwin platform plugins, filesystem helpers, test utilities, debugger/target APIs, LLVM filesystem utilities, and GoogleTest.

## Integration Points
This file exercises how Darwin platform code bridges dSYM contents, Python script-interpreter naming restrictions, target auto-load policy, and SDK safe path reporting.

## Risks
Tests are sensitive to exact warning text and temporary file layout. One visible test declaration contains duplicated fixture text, which may be intentional source content but is a maintainability hazard.

## Test/Build Signals
Passing signals correct version/build parsing, dSYM Python script matching, no nested-script loading, keyword/sanitized-name warnings, per-module auto-load overrides, and SDK `/usr/share/lldb` safe path discovery.
