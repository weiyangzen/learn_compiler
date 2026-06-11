# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport.cpp`
Purpose: the main broad-spectrum `dllexport` test for globals, functions, templates, classes, RTTI/vtables, inheritance, precedence vs `dllimport`, explicit/implicit instantiation, static locals, and many historical PR regressions across MSVC, GNU, Cygwin, PS4, and PS5. It encodes Clang’s expected Windows DLL-export semantics far beyond a single language feature.

Important symbols/configuration include helper macros (`USE`, `USEVAR`, `USEMEMFUNC`, `INST`, `INSTVAR`), exported globals/functions, template families (`VarTmpl`, `funcTmpl`, exported/imported class templates), many regression namespaces (`PR32992`, `InClassInits`, `pr34849`, `pr47683`), and classes such as `W`, `X`, `Z`, and `ACE_Service_Object`. Integration role: this is effectively an executable spec for export propagation, delayed emission, synthesized special members, COMDAT/vtable materialization, and ABI/version deltas like MSVC 2013 vs 2015. Risks/study notes: it mixes semantic rules and crash regressions, so edits can break seemingly unrelated checks; pay special attention to defaulted-member timing, partial specialization rules, and places where GNU/PS targets intentionally diverge from MSVC.
