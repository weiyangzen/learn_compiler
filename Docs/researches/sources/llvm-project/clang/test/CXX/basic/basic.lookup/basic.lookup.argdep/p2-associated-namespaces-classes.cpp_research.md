# Research: sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-associated-namespaces-classes.cpp

Source group: `group-005089-49075b1311fd`
Grouped report: `Docs/researches/groups/group-005089-49075b1311fd_research.md`

## `sources/llvm-project/clang/test/CXX/basic/basic.lookup/basic.lookup.argdep/p2-associated-namespaces-classes.cpp`
Purpose: broad ADL conformance test enumerating associated namespaces/classes for many argument categories. Important symbols: many namespaces (`adl_fundamental_type`, `adl_class_type`, `adl_class_template_specialization_type`, etc.), local types, lambdas, enums, pointers, arrays, function types, member pointers, overload sets. Dependencies/integration: pure Sema lookup behavior across modern C++ rules and CWG notes. Risks/study notes: this is a study file more than a single regression; comments explain the rule each subcase targets.
