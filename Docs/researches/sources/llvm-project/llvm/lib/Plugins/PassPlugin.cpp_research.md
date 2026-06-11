# Research: sources/llvm-project/llvm/lib/Plugins/PassPlugin.cpp

Source group: `group-006374-328eb8cc4c6e`
Grouped report: `Docs/researches/groups/group-006374-328eb8cc4c6e_research.md`

## `sources/llvm-project/llvm/lib/Plugins/PassPlugin.cpp`
- Purpose: runtime loader for new-pass-manager plugins.
- Important symbols/configuration: `PassPlugin::Load` opens a shared library with `sys::DynamicLibrary::getPermanentLibrary`, resolves `llvmGetPassPluginInfo`, calls it, and validates `APIVersion` against `LLVM_PLUGIN_API_VERSION`.
- Dependencies: depends on `llvm/Plugins/PassPlugin.h`, `sys::DynamicLibrary`, LLVM error machinery (`Expected`, `StringError`), and the plugin ABI contract implied by `llvmGetPassPluginInfo`.
- Integration role: this is the ABI boundary between LLVM core and external pass plugins. Successful loads return a `PassPlugin` carrying filename, library handle, and plugin metadata/callbacks.
- Risks: uses raw symbol lookup and reinterpret-cast of the entry point, so ABI/version mismatches are fatal at load time. Legacy plugins without the new entry point are explicitly rejected. `getPermanentLibrary` keeps the library loaded for process lifetime.
- Study notes: the important contract is not algorithmic but ABI-level: plugin authors must export `llvmGetPassPluginInfo` and match the current API version. This file is the minimal enforcement point.
