# Research: sources/llvm-project/clang/test/Analysis/bitwise-shift-pedantic.c

Source group: `group-005036-08adae152795`
Grouped report: `Docs/researches/groups/group-005036-08adae152795_research.md`

## `sources/llvm-project/clang/test/Analysis/bitwise-shift-pedantic.c`
Purpose: tests pedantic-mode extensions: negative left operands and concrete signed-left overflow, with C vs pre-C++20 differences. Key symbols/config: `core.BitwiseShift:Pedantic=true`, paired `expected,c` and `expected,cxx` notes. Integration role: locks stricter UB reporting rules beyond the default checker surface. Risk/study note: language-standard differences are deliberate here, especially around the sign bit.
