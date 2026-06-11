# Research: sources/llvm-project/clang/lib/CodeGen/MacroPPCallbacks.cpp

Source group: `group-004891-28b30d03613d`
Grouped report: `Docs/researches/groups/group-004891-28b30d03613d_research.md`

## `sources/llvm-project/clang/lib/CodeGen/MacroPPCallbacks.cpp`
Implements preprocessor callbacks that translate macro definitions/undefs and file-enter/exit events into debug-info macro records.

Important symbols/configuration:
- `writeMacroDefinition` formats macro names and replacement text, including function-like macros, GNU varargs, and `__VA_ARGS__`.
- `MacroPPCallbacks` tracks `Status`, `LastHashLoc`, `EnteredCommandLineIncludeFiles`, and a scope stack of `llvm::DIMacroFile*`.
- `FileEntered`/`FileExited` implement the state machine for `<built-in>`, optional `<command line>`, command-line includes, and the main file.
- `MacroDefined` and `MacroUndefined` emit DWARF macro info via `CGDebugInfo::CreateMacro`.

Dependencies and integration:
- Depends on `CodeGenerator`, `CGDebugInfo`, `Preprocessor`, `MacroInfo`, and source-manager classification helpers.
- Integration role is debug-info enrichment: it preserves macro provenance/scoping for DWARF consumers.

Risks:
- Scope correctness depends on the file-status state machine; off-by-one transitions would distort macro nesting in debug info.
- `getCorrectLocation` intentionally returns invalid locations for skipped-file scopes; consumers must treat that as line 0 semantics.
- Macro text reconstruction uses token spelling plus `hasLeadingSpace()`, which is pragmatic but not a full-fidelity source reserialization.

Study notes:
- Read the large comment describing expected file-enter/file-exit flow first; it explains the otherwise non-obvious `Status` transitions.
- `LastHashLoc` is only recorded in `InclusionDirective` and then consumed when creating temporary macro-file scopes.
