# Research: sources/llvm-project/clang/test/CodeGenCXX/eh-aggregated-inits.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/eh-aggregated-inits.cpp`

- Purpose: checks that memcpy-able aggregate members are initialized once, not redundantly, when combined with a non-trivial copied member.
- Important symbols/config: `Container` with memcpy-able `ImplicitCopy o1` and non-trivial `ExplicitCopy o2`; `CHECK-NOT: @llvm.memcpy` after the intended copy.
- Dependencies/integration: tests aggregate copy construction sequencing and synthesized memcpy usage.
- Risks/study notes: regression is duplicated initialization of trivial-ish members after successful non-trivial initialization; this is about correct staging of synthesized operations.
