# Research: sources/llvm-project/clang/test/SemaCXX/dllimport.cpp

Source group: `group-006072-c8e5acb67a61`
Grouped report: `Docs/researches/groups/group-006072-c8e5acb67a61_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dllimport.cpp`
- Purpose: exhaustive `SemaCXX` coverage for `__declspec(dllimport)` / `__attribute__((dllimport))` across variables, functions, templates, members, classes, lambdas, and DLL-attribute propagation.
- Important configuration: many `// RUN:` variants cover MS ABI, MinGW/Cygwin GNU mode, Itanium Windows, PS4/PS5, plus `-fms-extensions` or `-fdeclspec`, multiple language modes, and `-Wunsupported-dll-base-class-template`. Conditional expectations pivot on `MS`, `GNU`, `WI`, `PS`.
- Important symbols: marker types like `ImplicitInst_Imported`, `ExplicitSpec_*`; large families such as `ImportedVarTmpl`, `importedFuncTmpl`, `ImportMembers`, `ImportClassTmplMembers`, `CTMR`, `ImportClsTmplMemTmpl`, and derived-template cases like `DerivedFromTemplate*`.
- Dependencies/integration: this is tightly coupled to Clang’s attribute parsing, redeclaration merging, linkage checks, inline-function special cases, template instantiation/import propagation, and ABI-specific behavior for member/class import/export rules.
- Risks: highly expectation-dense and platform-conditional; semantic changes in redeclaration rules, inline handling, class-template propagation, or diagnostics can break many unrelated assertions. Some `FIXME` / `PR21406` comments mark known mismatches or intentionally unstable behavior.
- Study notes: read by semantic domain rather than top-to-bottom: invalid placements, globals, variable templates, functions, function templates, members, class templates, inheritance propagation, then lambda restrictions.
