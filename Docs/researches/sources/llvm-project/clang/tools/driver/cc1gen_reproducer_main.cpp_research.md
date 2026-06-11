# Research: sources/llvm-project/clang/tools/driver/cc1gen_reproducer_main.cpp

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/driver/cc1gen_reproducer_main.cpp`
Purpose: entry point for `clang -cc1gen-reproducer`, which reads a YAML invocation descriptor and emits files needed to reproduce a failing compilation.

Important symbols/configuration: YAML-mapped structs `UnsavedFileHash` and `ClangInvocationInfo`; `generateReproducerMetaInfo` serializes selected metadata into a JSON-like string; `generateReproducerForInvocationArguments` rebuilds a `Driver`, creates a `Compilation`, and asks it to generate compilation diagnostics/reproducer artifacts.

Dependencies/integration: depends on driver APIs, YAML I/O, VFS, and `llvm::ToolContext`. It uses `GetExecutablePath` from the driver side to normalize argv[0].

Risks/study notes: unsaved file hashes are parsed but only commented as future validation, not enforced. The input invocation file is always removed at the end, so this tool is destructive with respect to its descriptor.
