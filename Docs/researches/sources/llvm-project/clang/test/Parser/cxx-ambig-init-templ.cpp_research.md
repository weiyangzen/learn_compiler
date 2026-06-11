# Research: sources/llvm-project/clang/test/Parser/cxx-ambig-init-templ.cpp

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-ambig-init-templ.cpp`
- Purpose: stress-test parser disambiguation between default/member initializers, template-ids, operator names, pointer-to-members, and declarations in class scope under `-std=c++11`.
- Key items: `struct S` fields `k1`..`k12`, `mp*`, `np1`; nested templates `a`, `T2`, `T3`; namespaces `NoAnnotationTokens`, `ImplicitInstantiation`, `CWG325`, `Operators`, `ElaboratedTypeSpecifiers`, `PR20459`.
- Role / risks / notes: integration is purely parser + diagnostics (`-verify`), especially longest-match and annotation-token cleanup. Watch implicit instantiation during disambiguation (`HasError<int>`), operator-token parsing in template args, and cases where recovery intentionally accepts odd parses to avoid crashes.
