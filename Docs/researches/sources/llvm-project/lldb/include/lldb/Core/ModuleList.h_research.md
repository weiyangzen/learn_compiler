# Research: sources/llvm-project/lldb/include/lldb/Core/ModuleList.h

## Purpose
`ModuleList.h` defines a thread-safe collection of `ModuleSP` objects plus global module-list properties and shared-module cache operations. It is the main aggregation API for target modules and global module reuse.

## Important APIs/Data Structures
`ModuleListProperties` exposes settings for clang module cache path, external lookup, shared cache loading, LLDB index cache, symbol-on-demand, auto-download, and symlink mappings. `ModuleList` stores a vector of `ModuleSP`, recursive mutex, and optional `Notifier`. The notifier reports module add/remove/update/clear events. Static helpers manage shared modules.

## Control Flow
Clients append, replace, remove, clear, or swap modules under lock. Lookup methods iterate modules to find compile units, functions, symbols, globals, types, source files, line addresses, and symbol contexts. Shared-module APIs locate or create globally cached modules from `ModuleSpec` and can remove orphaned modules.

## Dependencies
The header depends on `Address`, `ModuleSpec`, settings/property infrastructure, file/status utilities, LLDB enums/types, LLVM `RWMutex`, and symbol/target forward declarations.

## Integration Points
Targets own module lists and use notifications for module load/unload events. Global settings drive module caching, symbol lookup, symbol downloads, shared-cache binary loading, and source symlink remapping.

## Risks
Notifier timing matters: target module load/unload notifications may be deferred but must run before resuming execution. `ModulesNoLocking` requires external locking. Orphan removal depends on shared-pointer use count assumptions.

## Test/Build Signals
Tests should cover append-if-needed, replace-equivalent, notifiers, shared-module creation/removal, thread-safe iteration, lookup delegation, source remapping, and property setters/getters.
