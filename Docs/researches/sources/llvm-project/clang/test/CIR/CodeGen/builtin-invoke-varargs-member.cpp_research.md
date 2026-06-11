# Research: sources/llvm-project/clang/test/CIR/CodeGen/builtin-invoke-varargs-member.cpp

Source group: `group-005054-bb1583b58bec`
Grouped report: `Docs/researches/groups/group-005054-bb1583b58bec_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/builtin-invoke-varargs-member.cpp`
- Purpose: validates `__builtin_invoke` on a pointer-to-member-function with varargs.
- Important symbols/config: `S::foo(int, ...)`, `invoke(S&, int (S::*)(int,...))`, `test()` passing `nullptr`.
- Dependencies/integration: checks CIR function-pointer type formation with varargs and indirect call emission; LLVM/OGCG expect a direct indirect-call signature `(ptr, i32, ...)`.
- Risks/study notes: narrow ABI-sensitive case. Pointer-to-member plus varargs is a useful stress point for type lowering and call formation.
