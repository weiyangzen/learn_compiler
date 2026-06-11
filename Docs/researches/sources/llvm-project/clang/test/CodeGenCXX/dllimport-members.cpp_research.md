# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport-members.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-members.cpp`
Purpose: mirror-image of `dllexport-members.cpp`, covering `__declspec(dllimport)` on members, nested classes, special members, defaulted members, allocation functions, member templates, and member variables across MSVC/GNU/Cygwin plus `-O1` cases. It checks when imported declarations stay as `declare dllimport`, when inline definitions are still emitted locally on GNU targets, and when MSVC lowers them to `available_externally dllimport`.

Important symbols are `ImportMembers`, `ImportMembers::Nested`, `ImportSpecials`, `ImportInlineSpecials`, `ImportDefaulted`, `ImportDefaultedDefs`, `ImportAlloc`, `MemFunTmpl`, `MemVarTmpl`, and `ClassTmplMem<int>`. Dependencies include helper templates/macros (`USEMF`, `USEMV`, `USESPECIALS`), ABI-specific special-member lowering, and the `ForceNonTrivial` imported member used to force non-trivial defaulted operations. Integration role: defines Clang’s import semantics for member-level constructs and the target split between MS ABI and GNU behavior. Risks/study notes: some explicit-specialization tests are marked `FIXME` and disabled under `MSABI`, signaling known unsupported/unstable corners.
