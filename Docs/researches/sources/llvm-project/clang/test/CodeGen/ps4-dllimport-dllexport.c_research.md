# Research: sources/llvm-project/clang/test/CodeGen/ps4-dllimport-dllexport.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ps4-dllimport-dllexport.c`
Purpose: verifies `dllimport`/`dllexport` lowering on PS4/PS5 targets. Important symbols are `export_int`, `import_int`, `export_declared_function`, `export_implemented_function`, `import_function`, and `call_imported_function`; dependency is `-fdeclspec` and PS4/PS5 triples. Integration role: checks symbol attributes and call declarations for Sony platform Windows-like semantics; risk is platform-specific.
