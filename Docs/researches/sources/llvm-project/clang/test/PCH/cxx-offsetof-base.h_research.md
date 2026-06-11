# Research: sources/llvm-project/clang/test/PCH/cxx-offsetof-base.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-offsetof-base.h`
Purpose: fixture defining `Base`, `Derived : Base`, and `int o = __builtin_offsetof(Derived, x);`. Dependencies/integration: builtin offset computation across base-class member access. Risk/study note: offset-of-base-member is a specialized AST form.
