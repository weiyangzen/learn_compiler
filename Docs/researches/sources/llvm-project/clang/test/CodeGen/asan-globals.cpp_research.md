# Research: sources/llvm-project/clang/test/CodeGen/asan-globals.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-globals.cpp`
Purpose: broad ASan/KASAN global instrumentation coverage including ignorelists, explicit no-sanitize attributes, dyninit tagging, sectioned globals, string literals, static locals, and ctor/dtor attributes. Important symbols are `global`, `dyn_init_global`, `attributed_global`, `disable_instrumentation_global`, `ignorelisted_global`, `sectioned_global`, `__special_global`, `static_var`, and `external_global`; config includes ignorelist files and unwind-table mode. Integration role is core sanitizer global discovery and annotation; risks are off-by-one registration counts, ignoring ignorelists, instrumenting forbidden globals, or synthesizing ctors/dtors with wrong attributes.
