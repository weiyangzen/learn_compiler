# Research: sources/llvm-project/clang/test/CodeGenCXX/guard_nocf.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/guard_nocf.cpp`
- Purpose: validates propagation of the Windows `guard(nocf)` attribute to indirect call sites.
- Important symbols/config: uses `__declspec(guard(nocf))`, GNU-style attribute, C++11 attribute, redeclarations, inlining, virtual overrides, and negative cases (`cf0`, `cf1`, `Derived1::cf2`).
- Dependencies/integration: MS ABI and MinGW targets; `CHECK` inspects call-site attribute bundles rather than just function attributes.
- Risks/study notes: security-related lowering test; ensures the attribute is attached precisely where intended and not inherited too broadly.
