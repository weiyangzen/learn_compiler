# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-musttail.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-musttail.cpp`
- Purpose: extensive coverage for `[[clang::musttail]]` on returns to free functions, member functions, function pointers, templates, virtual calls, sret returns, and trivial/local-object cases.
- Important symbols/config: `Func1`..`Func14`, `Foo::TailFrom*`, `Struct3::NonConstMemberFunction`, lambda/function-pointer tests, and aggregate-return tests all check `musttail call` preservation. It also runs `opt -passes=verify` to validate the produced IR.
- Dependencies/integration: exercises ABI compatibility rules, implicit object parameters, VLA cleanup interactions, trivial destructor elision, and sret lowering.
- Risks: very sensitive to calling-convention and ABI details; a small front-end change can invalidate many checks. Study note: musttail eligibility is about final lowered signature compatibility, not just apparent source-level similarity.
