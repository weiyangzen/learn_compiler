# Research: sources/llvm-project/clang/test/CodeGen/dso-local-executable.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/dso-local-executable.c`
Purpose: wide target/config matrix for `dso_local` inference on executables, COFF/MinGW/Cygwin, TLS modes, `-fdirect-access-external-data`, PIE, static relocation, and `-fno-plt`. Symbols `baz`, `import_var`, `weak_bar`, `bar`, `foo`, `zed`, `thread_var`, `local_thread_var`; study note is this is ABI/linkage-heavy and sensitive to target-specific import/TLS models.
