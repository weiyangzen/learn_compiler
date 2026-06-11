# Research: sources/llvm-project/clang/test/CodeGenCXX/goto.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/goto.cpp`
- Purpose: regression for cleanup generation in the presence of `try`/`catch`, heap allocation, temporaries, and early `return` inside templated code.
- Important symbols/config: `test0::test<X>` constructs `A y`, `A z`, `new V()`, may `return` from within `try`; checks differ between C++98 and C++11 around destructor call vs invoke.
- Dependencies/integration: Darwin x86_64 with exceptions enabled; exercises EH cleanups, landing pads, and standard-version differences.
- Risks/study notes: control-flow heavy and brittle; useful for studying when Clang emits `invoke` versus plain `call` around cleanup-relevant destructors.
