# Research: sources/llvm-project/clang/examples/PluginsOrder/PluginsOrder.cpp

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/examples/PluginsOrder/PluginsOrder.cpp`
Defines four tiny `PluginASTAction` variants returning different `ActionType`s: `AddBeforeMainAction`, `AddAfterMainAction`, `CmdlineAfterMainAction`, and `CmdlineBeforeMainAction`. Each consumer prints a distinct marker in `HandleTranslationUnit`, so the plugin demonstrates execution ordering semantics of frontend plugins. Integration role is educational; risks are minimal and behavior is intentionally side-effect-only.
