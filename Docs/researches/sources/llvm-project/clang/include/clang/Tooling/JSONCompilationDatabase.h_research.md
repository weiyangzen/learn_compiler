# Research: sources/llvm-project/clang/include/clang/Tooling/JSONCompilationDatabase.h

Source group: `group-004817-7aa4db8eb0fb`
Grouped report: `Docs/researches/groups/group-004817-7aa4db8eb0fb_research.md`

## `sources/llvm-project/clang/include/clang/Tooling/JSONCompilationDatabase.h`
- JSON/YAML-backed compilation database implementation for `compile_commands.json`.
- Supports loading from file/buffer, GNU/Windows/autodetected command-line syntax, indexing by file, full command enumeration, and file matching via `FileMatchTrie`; internal storage keeps YAML scalar nodes alive via the owning `MemoryBuffer`/`yaml::Stream`.
- Risk/study note: returned commands depend on path matching and parser interpretation of `command` vs `arguments`; absolute-path/symlink caveats are called out in the API comment.
