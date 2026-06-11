# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-callback.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-callback.cpp`
- Purpose: tests lowering of Clang’s `callback` attribute into LLVM `!callback` metadata on function definitions, including virtuals and explicit object parameters.
- Important symbols/config: `Base::no_args_*`, `this_unknown_this`, and `ExplicitParameterObject::*` validate index-based and identifier-based callback argument encoding; `Derived_2::virtual_1` intentionally lacks metadata when override omits the attribute.
- Dependencies/integration: relies on C++23 explicit object parameter syntax (`this T* self`), virtual dispatch semantics, and LLVM callback metadata schema such as `!{i64 1, i64 0, i1 false}`.
- Risks: semantic corner cases around overriding methods with/without callback metadata are only lightly documented here; TODO notes inconsistent callback attributes on one method may deserve diagnostics. Study this file for mapping user-facing callback syntax to metadata operand positions.
