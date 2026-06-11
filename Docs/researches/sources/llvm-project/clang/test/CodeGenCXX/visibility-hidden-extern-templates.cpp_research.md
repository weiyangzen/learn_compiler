# Research: sources/llvm-project/clang/test/CodeGenCXX/visibility-hidden-extern-templates.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/visibility-hidden-extern-templates.cpp`
Purpose: ensure extern-template declarations under `-fvisibility=hidden` interact correctly with emitted and non-emitted inline/template members. `X<int>` definitions should be hidden and emitted where instantiated; `X<char>` with only `extern template` leaves `f()` declared and `g()` available_externally. Study note: it distinguishes declaration suppression from visibility propagation.
