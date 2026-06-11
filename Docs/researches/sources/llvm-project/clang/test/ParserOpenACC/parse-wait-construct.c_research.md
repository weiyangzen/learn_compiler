# Research: sources/llvm-project/clang/test/ParserOpenACC/parse-wait-construct.c

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/ParserOpenACC/parse-wait-construct.c`
Purpose: parser/sema coverage for standalone `#pragma acc wait`, mirroring the clause test but for directive-level diagnostics. Important configuration: no loop/body required for most cases because `wait` is standalone. Risks/study notes: wording differs from clause parsing (`OpenACC directive 'wait' requires...`), so this file prevents accidental diagnostic unification where the frontend intends construct-specific messages.
