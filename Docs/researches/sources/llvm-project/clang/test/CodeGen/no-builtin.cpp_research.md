# Research: sources/llvm-project/clang/test/CodeGen/no-builtin.cpp

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-builtin.cpp`
Purpose: C++ variant of `no_builtin` testing, including duplicate attributes, merged attributes, method definitions, and call-site propagation.  
Important symbols/configuration: `foo_no_mempcy`, `foo_no_builtins`, `separate_attrs`, classes `A`/`B`, virtual `foo()`, and `call_foo_no_mempcy`; checks that direct calls inherit `no-builtin-memcpy` while virtual dispatch does not.  
Dependencies/integration: combines C++ mangling, ODR-emitted member functions, vtable-based calls, and attribute merging.  
Risks/study notes: especially useful for understanding where `no_builtin` is a callee property versus a call-site annotation; virtual calls intentionally stay unannotated.
