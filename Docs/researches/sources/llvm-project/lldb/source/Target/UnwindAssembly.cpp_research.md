# Research: sources/llvm-project/lldb/source/Target/UnwindAssembly.cpp

## Purpose
`UnwindAssembly.cpp` provides the common factory mechanism for architecture-specific unwind-assembly plugins and stores the architecture associated with an unwind-assembly instance.

## Important APIs and data structures
- `UnwindAssembly::FindPlugin(const ArchSpec &arch)` iterates registered create callbacks.
- `PluginManager::GetUnwindAssemblyCreateCallbacks()` supplies candidate factories.
- `UnwindAssembly::UnwindAssembly(const ArchSpec &arch)` initializes `m_arch`.
- `UnwindAssemblySP` is the shared-pointer result type.

## Control flow
`FindPlugin()` loops over all registered unwind-assembly callbacks, invokes each with the requested architecture, and returns the first non-null plugin. If no callback can create a plugin, it returns `nullptr`. The constructor simply stores the architecture for later plugin use.

## Dependencies
The file depends on `UnwindAssembly.h`, `PluginInterface`, `PluginManager`, `ArchSpec`, and LLDB private declarations.

## Integration points
Register-context and unwind-plan code use this factory to locate an assembly analyzer capable of producing unwind information for a target architecture. Plugins register with `PluginManager` and decide internally whether the architecture is supported.

## Risks
Plugin selection is first-match-wins, so registration order can affect behavior if multiple callbacks support the same architecture. The factory returns null without diagnostics, leaving callers responsible for fallback behavior or user-facing errors.

## Test/build signals
Tests should cover no registered plugin, first callback returns null and later callback succeeds, and architecture-specific plugin acceptance. Build coverage is small and tied to Core plugin-manager linkage.
