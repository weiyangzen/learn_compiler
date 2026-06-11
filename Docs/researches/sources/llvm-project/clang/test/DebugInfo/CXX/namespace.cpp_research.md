# Research: sources/llvm-project/clang/test/DebugInfo/CXX/namespace.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/namespace.cpp`
Comprehensive namespace/import debug-info test covering nested namespaces, inline namespaces, aliases, `using namespace`, imported declarations, forward declarations, and differences between limited, line-tables-only, directives-only, and standalone emission. It hinges on `DINamespace`, `DIImportedEntity`, `DIGlobalVariable`, and `DISubprogram` wiring; the main risk is scope/import loss or incorrect retention under limited debug modes.
