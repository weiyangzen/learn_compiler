# Research: sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-call.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-indirect-call.cpp`
- Purpose: Similar Apple kext regression focused on qualified virtual calls through template bases and the resulting forced template method/vtable emission.
- Key points: `FUNC(Base*)` should load `Base::abc` from `_ZTV4Base`; `f(SubTempl<int>*)` qualified-calls `Templ::f()`, which forces `Templ<int>::f` and `Templ<int>::g` plus `_ZTV5TemplIiE` emission. Study note: outside kext mode these calls would usually be much simpler, so the file is specifically about kernel-mode indirect dispatch rules.
