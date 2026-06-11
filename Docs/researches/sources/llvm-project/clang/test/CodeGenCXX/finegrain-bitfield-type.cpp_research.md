# Research: sources/llvm-project/clang/test/CodeGenCXX/finegrain-bitfield-type.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/finegrain-bitfield-type.cpp`

- Purpose: verifies struct LLVM types under `-ffine-grained-bitfield-accesses` are split into smaller storage units instead of monolithic packed integers.
- Important symbols/config: `S4` and `S5`, with expected LLVM types using `i32`/`i16` pieces rather than `i48`/`i80`.
- Dependencies/integration: targets record-layout/type-lowering, not field read/write code.
- Risks/study notes: architecture choice matters: X86-64 and RISC-V are both checked to show this is type-layout policy, not just native-small-int availability.
