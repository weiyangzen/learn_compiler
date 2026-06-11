# Research: sources/llvm-project/clang/include/clang/Basic/ABIVersions.def

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Basic/ABIVersions.def`
- Purpose: X-macro database enumerating Clang ABI compatibility modes and documenting the intentional behavior regressions preserved for each mode.
- Important symbols/configuration: requires `ABI_VER_MAJOR_MINOR`, `ABI_VER_MAJOR`, and `ABI_VER_LATEST` to be defined together; entries cover versions 3.8 through 21 and `Latest`, with comments describing exact compatibility quirks.
- Dependencies/integration: included by code that builds ABI-version enums, parsers, or compatibility switches; the comments are effectively the behavioral spec for historical modes. Risks/study notes: version-to-bug mapping is ABI-critical and easy to misuse if consumers ignore the documented semantics; the preprocessor guard intentionally fails partial macro setup.
