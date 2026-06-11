# Research: sources/llvm-project/clang/lib/CodeGen/MacroPPCallbacks.h

Source group: `group-004891-28b30d03613d`
Grouped report: `Docs/researches/groups/group-004891-28b30d03613d_research.md`

## `sources/llvm-project/clang/lib/CodeGen/MacroPPCallbacks.h`
Declares the PP-callback adapter used to emit macro debug info during preprocessing.

Important symbols/configuration:
- `MacroPPCallbacks : public PPCallbacks`.
- Core state: `CodeGenerator *Gen`, `Preprocessor &PP`, `LastHashLoc`, `EnteredCommandLineIncludeFiles`, `Status`, and `Scopes`.
- Declares helper methods for scope resolution, location filtering, macro formatting, and file-enter/file-exit handling.
- Public overrides are `FileChanged`, `InclusionDirective`, `MacroDefined`, and `MacroUndefined`.

Dependencies and integration:
- Depends on `clang/Lex/PPCallbacks.h`; forward-declares `DIMacroFile`, `Preprocessor`, `MacroInfo`, and `CodeGenerator`.
- Designed as a preprocessing-side hook that feeds codegen debug-info machinery without owning debug state itself.

Risks:
- The enum-driven scope model is implicit protocol state; callers rely on callback ordering from the preprocessor.
- `Scopes` mirrors inclusion nesting and must stay balanced with enter/exit events.

Study notes:
- The header documents intent well: file-scope tracking plus macro serialization.
- Most behavior is private helper orchestration; the public surface is just the PP callback contract.
