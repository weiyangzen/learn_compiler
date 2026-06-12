# Research: sources/llvm-project/lldb/source/Core/ModuleList.cpp

## Purpose
`ModuleList.cpp` implements LLDB's ordered collection of modules plus the process-wide shared module cache. It handles module insertion/removal, executable ordering, search fan-out, shared-module lookup and creation, orphan removal, global module-list properties, scripting resource loading, symbol preloading, and shared lookup acceleration by filename.

The file is a major integration layer between targets, platforms, modules, object files, symbol locators, scripting interpreters, and debugger settings.

## Important APIs/Data Structures
- `ModuleListProperties` owns the `symbols` property collection and accessors for external lookup, symbol auto-download, shared cache binary loading, Clang module cache path, LLDB index cache path, index cache limits, symlink mappings, and symbol-on-demand loading.
- `ModuleList` stores `m_modules`, protects it with `m_modules_mutex`, and optionally uses a `Notifier`.
- Collection APIs include `Append`, `AppendIfNeeded`, `ReplaceEquivalent`, `Remove`, `RemoveOrphans`, `Clear`, `GetModuleAtIndex`, `GetSize`, `ForEach`, `AnyOf`, `Swap`, and `Dump`.
- Search APIs fan out to modules for functions, function symbols, compile units, global variables, symbols, types, source files, line addresses, file addresses, and symbol contexts.
- The private `SharedModuleList` wraps a `ModuleList` plus `m_name_to_modules`, a `DenseMap<ConstString, SmallVector<ModuleSP>>` keyed by module filename for faster `ModuleSpec` matching.
- `SharedModuleListInfo` contains the singleton shared list and global module-list properties, intentionally leaked through `GetSharedModuleListInfo`.
- `ModuleList::GetSharedModule` is the central shared-cache get-or-create path.
- Scripting resource helpers include `LoadScriptingModule`, `LoadScriptingResourceInTargetForModule`, and `LoadScriptingResourcesInTarget`.
- `PreloadSymbols` optionally uses `Debugger::GetThreadPool` and `llvm::ThreadPoolTaskGroup`.

## Control Flow
Appending a module locks the list, preserves an executable module at index zero when possible, then releases the lock before notifying listeners. Replacement removes equivalent modules based on path, platform path, and architecture, then appends the new module. Orphan removal repeatedly scans until no module has only list/cache ownership remaining.

Most search functions lock the module list and call the corresponding `Module` method on each module. Function auto-name searches first build language-aware `Module::LookupInfo` records, perform module searches, then prune newly added results to remove false positives. Address resolution prefers the module already attached to a section-offset address and falls back to scanning all modules.

The shared module cache uses `SharedModuleList`. It first searches the filename map, then the full list as a fallback. `GetSharedModule` locks the shared list, checks for existing matching modules, removes changed modules, optionally asks a platform locate callback, tries direct module creation, tries target executable search paths, and finally calls `PluginManager::LocateExecutableObjectFile`. Valid non-stub object files are inserted via `ReplaceEquivalent`; errors are returned when expected files cannot be found or opened with the requested architecture/UUID.

Scripting resource loading copies the module list before executing script loading to avoid holding `m_modules_mutex` while arbitrary script initialization runs. Per-module loading asks the platform for resource files, checks trust and load policy, warns when manual import is required, and invokes the debugger's `ScriptInterpreter` for allowed scripts.

## Dependencies
This file depends on LLDB core types (`Debugger`, `Module`, `ModuleSpec`, `PluginManager`), interpreter option/property types, `ObjectFile`, `SymbolContext`, type and variable lists, `Platform`, `Target`, file-system utilities, logging, UUIDs, and script interpreter support. It uses LLVM threading primitives, `ThreadPool`, filesystem helpers, and Clang's driver helper for the default module cache path.

## Integration Points
`Module.cpp` supplies the per-module operations that this file aggregates. `PluginManager.cpp` supplies symbol locator callbacks used by `GetSharedModule`. `Platform` integrations include module locate callbacks, scripting resource discovery, and trust decisions. `Debugger` integrations include properties, script language, script interpreter, warnings, and thread-pool-backed symbol preloading. `ObjectFile` integration is used to reject stub libraries and keep executable modules first.

The shared module list is a process-wide cache used by targets to avoid recreating identical modules. The notifier callbacks provide integration for target/module-list observers.

## Risks
- Several methods call other `ModuleList` methods while holding `m_modules_mutex`; the recursive mutex allows this but can hide lock-order issues.
- `RemoveImpl` with notifier calls can happen while holding `m_modules_mutex`, unlike append notification, which is deliberately outside the lock.
- Shared cache correctness depends on filename-map consistency with the underlying list; replacement and orphan-removal paths must update both.
- `GetSharedModule` holds the shared-list mutex while creating modules and locating files, which serializes module creation and can block other cache users.
- Existing modules are invalidated by modification-time checks only in selected paths; UUID-based lookup bypasses filename indexing and some mtime logic.
- The error branch after `LocateExecutableObjectFile` contains a comment questioning a path-existence check, indicating potentially confusing or stale control flow.
- Scripting resource loading must balance convenience with trust warnings; auto-loading untrusted scripts is intentionally gated.
- Parallel `PreloadSymbols` can increase pressure on symbol-file/object-file lazy loading and module locks.

## Test/Build Signals
Build signals cover property definitions from `CoreProperties.inc`, module/search APIs, plugin-manager symbol locator APIs, platform scripting APIs, and LLVM thread-pool support. Behavioral tests should cover append ordering for executables, duplicate prevention, equivalent replacement, orphan removal with and without mandatory locking, shared-module reuse and replacement after file modification, direct and located module creation, UUID/architecture mismatch errors, search fan-out and pruning, scripting-resource trust policies, symlink mapping property updates, and serial versus parallel symbol preloading.
