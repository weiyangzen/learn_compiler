# Research: sources/llvm-project/clang/test/CIR/CodeGen/global-decomp-decls.cpp

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/global-decomp-decls.cpp`
- Purpose: tests global structured bindings backed by globals, temporaries, references, and destructor-bearing types.
- Important symbols: `Type`, `DtorType`, `t`, `dt`, bindings `t1/t2/t3`, `t11/t12/t13`, `dt1/dt2/dt3`, and `use()`.
- Dependencies/integration: verifies synthesized backing globals with mangled `_ZDC...` names, copy/memcpy initialization, reference backing storage `_ZGR...`, and destructor registration via `__cxa_atexit`.
- Risks/study notes: binding storage ABI is visible and mangled-name-sensitive, so the test is useful for tracking CIR ABI surface. `use()` also checks later field access shape from those synthesized globals.
