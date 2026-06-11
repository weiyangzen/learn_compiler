# Research: sources/llvm-project/clang/test/CodeGenCXX/stack-reuse-exceptions.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/stack-reuse-exceptions.cpp`
Exercises lifetime marker emission for temporary aggregates across normal and exceptional paths, both with plain cleanups and inside `try`/`catch`. Key symbols are `Large`, `NontrivialDtor`, and the three test functions; `-O1`, exceptions enabled, and `-simplifycfg-sink-common=false` are required so `invoke` and `llvm.lifetime.*` remain visible. Integration role is Clang IR cleanup generation under EH; the visible risk is the documented gap for aggregate by-value temporaries, which is worth studying alongside any future stack-slot reuse changes.
