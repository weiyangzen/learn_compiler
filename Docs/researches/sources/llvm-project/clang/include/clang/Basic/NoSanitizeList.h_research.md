# Research: sources/llvm-project/clang/include/clang/Basic/NoSanitizeList.h

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/NoSanitizeList.h`
- Wrapper around sanitizer special-case lists for selectively disabling or categorizing instrumentation.
- Important symbols:
  - `NoSanitizeList` holds `std::unique_ptr<SanitizerSpecialCaseList>` and `SourceManager &`.
  - Query APIs by entity kind: `containsGlobal`, `containsType`, `containsFunction`, `containsFile`, `containsMainFile`, `containsLocation`.
  - Internal helper `containsPrefix`.
- Dependencies/configuration:
  - Constructed from a vector of path strings originating from `LangOptions::NoSanitizeFiles`.
  - Depends on `SanitizerMask`, `SourceManager`, and `SourceLocation`.
- Integration role:
  - Frontend/codegen gating point for applying sanitizer ignorelists and categories.
- Risks:
  - Matching semantics are hidden in the underlying special-case list; this wrapper mainly routes entity types and source locations.
- Study notes:
  - Useful companion to the sanitizer-related fields in `LangOptions`.
