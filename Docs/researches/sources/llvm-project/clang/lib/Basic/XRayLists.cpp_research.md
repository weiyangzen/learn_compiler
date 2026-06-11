# Research: sources/llvm-project/clang/lib/Basic/XRayLists.cpp

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/XRayLists.cpp`
- Purpose: Implements XRay function/file filtering using user-provided special-case list files.
- Important symbols/configuration: `XRayFunctionFilter` owns three `llvm::SpecialCaseList`s: always, never, and unified attribute list; query APIs are `shouldImbueFunction`, `shouldImbueFunctionsInFile`, and `shouldImbueLocation`.
- Dependencies/integration: Uses `SourceManager`, `FileManager`, and VFS-backed `SpecialCaseList::createOrDie`; bridges command-line/configured lists into frontend instrumentation decisions.
- Risks/study notes: Deprecated always/never lists are still checked before/alongside the newer attr list; precedence is “always” before “never”; `createOrDie` implies invalid list files are fatal at construction time.
