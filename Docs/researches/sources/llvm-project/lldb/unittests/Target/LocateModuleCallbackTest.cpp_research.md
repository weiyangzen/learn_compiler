# Research: sources/llvm-project/lldb/unittests/Target/LocateModuleCallbackTest.cpp

## Purpose
This large test file validates Android platform locate-module callback behavior, module cache fallback, symbol-file selection, Breakpad symbol integration, UUID discovery from a process, and platform fallback when no target is available.

## Important APIs/Data Structures
Important types include `PlatformAndroid`, `PlatformLinux`, `ModuleCache`, `ModuleSpec`, `ModuleList`, `Target`, `Process`, `MockProcess`, `ObjectFileELF`, `ObjectFileBreakpad`, `SymbolFileBreakpad`, `SymbolFileSymtab`, `FileSpec`, `ArchSpec`, and `SymbolContextList`. Constants define the remote path, cache layout, UUID, architecture, function symbols, and expected module size.

## Control Flow
The fixture initializes subsystems, sets a temp module cache directory, creates a debugger, Android platform, target, and mock process whose `GetModuleSpec` can fill in UUID data. Helper functions build empty or populated cache trees and validate loaded modules/symbol availability. Tests vary cache state and callback behavior: absent callback, callback failure, no files, nonexistent files, module-only success, symbol-only success, Breakpad symbols, multiple symbol choices, UUID-less initial requests resolved by platform/process, target-vs-ModuleSpec platform preference, direct `ModuleList::GetSharedModule`, and `ModuleCache::Get` bypassing callbacks.

## Dependencies
The file depends on Android, Linux, ELF, Breakpad, Symtab, FileSystem, HostInfo, Debugger, and PluginManager initialization. It requires registered input artifacts `AndroidModule.so`, `AndroidModule.unstripped.so`, and `AndroidModule.so.sym`.

## Integration Points
This is an integration test across platform remote module lookup, module caching, symbol discovery, callback contracts, and module loading. It protects behavior used during Android remote debugging and launch-mode main executable resolution.

## Risks
The tests are sensitive to UUID, object size, cache path layout, callback call counts, and input artifact contents. Shared module cache state must be cleaned with `ModuleList::RemoveSharedModule` to avoid cross-test contamination.

## Test/Build Signals
Signals include successful/failed module creation as expected, exact callback counts, module file/symbol file paths, UUID/platform-file-spec checks, and symbol lookup differences between stripped, unstripped, and Breakpad symbol sources.
