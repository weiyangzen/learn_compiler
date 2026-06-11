# Research: sources/llvm-project/clang/test/CodeGenCXX/eh-aggregated-inits-unwind.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/eh-aggregated-inits-unwind.cpp`

- Purpose: ensures aggregate-member cleanups during unwind compute member addresses with proper GEPs, not brittle pointer bitcasts.
- Important symbols/config: `Container` with `ImplicitCopy o1` and throwing-copy `ThrowCopy o2`; `Container c2(c1)` triggers copy-init path.
- Dependencies/integration: focuses on IR address calculation for EH destructors in synthesized aggregate copy code.
- Risks/study notes: this is a structural IR correctness test; wrong addressing could silently mis-destroy subobjects on targets with stricter aliasing/layout expectations.
