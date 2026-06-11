# Research: sources/llvm-project/clang/lib/Tooling/CompilationDatabase.cpp

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Tooling/CompilationDatabase.cpp`
Purpose: implements compilation database loading/autodetection, fixed compilation database parsing, and plugin registration. Important symbols: `CompilationDatabase::{loadFromDirectory,autoDetectFromSource,autoDetectFromDirectory,getAllCompileCommands}`, `FixedCompilationDatabase::{loadFromCommandLine,loadFromFile,loadFromBuffer,getCompileCommands}`, and helpers `stripPositionalArgs`, `CompileJobAnalyzer`, `UnusedInputDiagConsumer`, `GetClangToolCommand`. Dependencies/integration: interacts with Clang driver APIs to normalize user-provided compile flags, plugin registry for DB backends, filesystem/path utilities, and fixed database text files (`compile_flags.txt`). Risks/study notes: command-line stripping is subtle and depends on building a synthetic driver compilation with `-c placeholder.cpp`, then removing real inputs and unused driver flags. Error handling is still string-based in many paths, and comments note this should migrate toward `Expected`.
