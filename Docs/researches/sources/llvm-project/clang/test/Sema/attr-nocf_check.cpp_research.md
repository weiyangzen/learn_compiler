# Research: sources/llvm-project/clang/test/Sema/attr-nocf_check.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nocf_check.cpp`
Purpose: C++ version of `nocf_check` coverage using `[[gnu::nocf_check]]`, with stricter type-placement diagnostics than C. Key study points are function-pointer typedef acceptance, hard errors for applying the attribute to `int`, and mismatch on initialization; this helps validate attributed type propagation in the C++ type system.
