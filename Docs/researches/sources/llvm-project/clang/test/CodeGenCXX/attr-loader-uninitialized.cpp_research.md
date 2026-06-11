# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-loader-uninitialized.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-loader-uninitialized.cpp`
- Purpose: tests `[[clang::loader_uninitialized]]`/`__attribute__((loader_uninitialized))` on globals and statics, ensuring they are emitted as `undef` rather than zero-initialized storage.
- Important symbols/config: covers plain globals, internal statics, local statics, arrays, trivial class objects, templates, and incomplete-template instantiations.
- Dependencies/integration: targets global variable emission, not runtime behavior; all checks are on initializers (`undef`) and linkage.
- Risks: no negative coverage for non-trivial types or rejected placements beyond one comment. Useful to see attribute placement differences like `double arr2 [[clang::loader_uninitialized]] [4];`.
