# Research: sources/llvm-project/clang/include/clang/Tooling/CompilationDatabasePluginRegistry.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/CompilationDatabasePluginRegistry.h`
- Plugin interface and LLVM registry alias for custom compilation database providers discovered by `loadFromDirectory`-style flows.
- `CompilationDatabasePlugin` is a single-method interface returning `std::unique_ptr<CompilationDatabase>` from a directory.
- ABI relevance: exported registry template is annotated with `CLANG_TEMPLATE_ABI`, tying this header back to shared-library visibility policy.
