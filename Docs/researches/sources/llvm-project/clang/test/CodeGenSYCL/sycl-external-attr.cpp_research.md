# Research: sources/llvm-project/clang/test/CodeGenSYCL/sycl-external-attr.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/sycl-external-attr.cpp`
- Purpose: Defines emission rules for `[[clang::sycl_external]]` on functions, methods, templates, and declarations.
- Important symbols/config: emitted versus suppressed cases for used/unused definitions, constexpr, decl-only, device-only external refs, member functions, explicit specializations/instantiations.
- Dependencies/integration/risk: This is symbol-visibility policy for device IR. Risk is either dead code bloat from over-emission or missing device references from under-emission.
