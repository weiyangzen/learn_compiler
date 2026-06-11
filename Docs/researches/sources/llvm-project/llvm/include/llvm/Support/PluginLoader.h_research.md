# Research: sources/llvm-project/llvm/include/llvm/Support/PluginLoader.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/PluginLoader.h`
- Purpose: injects a `-load` command-line option into a tool so arbitrary shared libraries can be loaded into the process.
- Key symbols: `PluginLoader` assignment operator, `getNumPlugins`, `getPlugin`, and optional global `cl::opt<PluginLoader> LoadOpt`.
- Dependencies/integration/risk: integrates directly with `CommandLine.h` unless `DONT_GET_PLUGIN_LOADER_OPTION` suppresses it. Major risk is ODR/global-state sensitivity: the header warns it must only be included once per program because it defines a static option instance.
