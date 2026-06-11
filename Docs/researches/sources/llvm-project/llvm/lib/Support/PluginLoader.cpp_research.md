# Research: sources/llvm-project/llvm/lib/Support/PluginLoader.cpp

Source group: `group-006388-9b2de14c11fd`
Grouped report: `Docs/researches/groups/group-006388-9b2de14c11fd_research.md`

## `sources/llvm-project/llvm/lib/Support/PluginLoader.cpp`
- Purpose: implementation of the `-load` command-line option for permanently loading plugins.
- Important symbols: process-global `Plugins` store, `PluginLoader::operator=`, `getNumPlugins`, `getPlugin`.
- Dependencies/integration: uses `DynamicLibrary`, `SmartMutex`, and `errs()`; integrates with LLVM command-line parsing.
- Risks/study notes: loads are permanent and never unloaded. Errors are reported to stderr and ignored. `getPlugin()` returns a mutable reference after releasing the lock, so concurrent mutation of the plugin list would be unsafe.
