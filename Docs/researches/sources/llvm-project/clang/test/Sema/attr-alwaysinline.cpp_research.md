# Research: sources/llvm-project/clang/test/Sema/attr-alwaysinline.cpp

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-alwaysinline.cpp`
Purpose: C++ test for statement-form `[[clang::always_inline]]`, conflicts with function attrs (`noinline`, `flatten`), misuse on non-statements, and template-instantiation behavior. Important symbols are `always_inline_fn`, `flatten_fn`, `noinline_fn`, `foo`, recursive templates `foo<D>` / `baz<D>` / `variadic_baz`, and call-site notes. Dependencies are C++17-ish attributes, template instantiation diagnostics, and statement-attribute precedence logic. Integration role: specifies how call-site forcing interacts with callee declarations, including repeated instantiation warning suppression behavior. Risks/study notes: variadic template expansion intentionally re-triggers warnings; this is diagnostic accounting as much as correctness.
