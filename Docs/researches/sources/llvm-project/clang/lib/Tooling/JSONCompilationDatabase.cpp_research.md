# Research: sources/llvm-project/clang/lib/Tooling/JSONCompilationDatabase.cpp

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/JSONCompilationDatabase.cpp`

- Purpose: implements loading/parsing/querying `compile_commands.json` and registers the JSON compilation database plugin.
- Important symbols: `CommandLineArgumentParser`, `unescapeCommandLine`, `JSONCompilationDatabasePlugin`, `JSONCompilationDatabase::loadFromFile/loadFromBuffer/parse/getCompileCommands`, `unwrapCommand`, `nodeToCommandLine`.
- Core logic: parses YAML/JSON array objects with `directory`, `file`, and either `command` or `arguments`; normalizes file paths; builds `IndexByFile`, `AllCommands`, and `MatchTrie`; converts single-string commands using GNU or Windows tokenization.
- Dependencies: LLVM YAML parser, VFS/memory buffer/path utilities, command-line tokenizer, `CompilationDatabasePluginRegistry`, plus tooling helpers `expandResponseFiles`, `inferMissingCompileCommands`, and `inferTargetAndDriverMode`.
- Integration role: main entry point for on-disk compilation databases; plugin loader searches for `compile_commands.json` in a directory and then layers additional wrappers for response files, missing-command inference, and target/driver-mode inference.
- Risks: parser is strict and rejects unknown keys; GNU string parser is simple and only models documented escape behavior here; wrapper unwrapping only knows `distcc`, `ccache`, `sccache`; path matching depends on normalized native paths.
- Study notes: `command` vs `arguments` handling and wrapper stripping are the highest-value parts when debugging tool invocation mismatches.
