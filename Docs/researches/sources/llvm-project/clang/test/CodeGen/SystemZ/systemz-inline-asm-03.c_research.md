# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm-03.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-inline-asm-03.c`
- Purpose: validates SystemZ inline-asm address constraint lowering for memory operands accepted by `lay`.
- Important symbols/config: globals `A`, `Idx`, `Addr`; functions `fun_BD12_*`, `fun_BDX12_*`, `fun_BD20_*`, `fun_BDX20_*` cover base+displacement and base+displacement+index forms using constraints `ZQ`, `ZR`, `ZS`, `ZT`, and generic `p`.
- Dependencies/integration: checks emitted IR asm constraints (`"=r,^ZQ"`, etc.) and pointer expressions like `&A[100]`, `&A[Idx + 1000]`. This ties Clang’s constraint parser to LLVM IR inline-asm constraint strings.
- Risks/study notes: these tests are narrow but important because address constraint misclassification can surface only in backend asm selection. The distinction between constant and indexed addresses is the core study point.
