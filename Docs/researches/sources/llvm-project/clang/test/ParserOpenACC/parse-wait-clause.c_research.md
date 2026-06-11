# Research: sources/llvm-project/clang/test/ParserOpenACC/parse-wait-clause.c

Source group: `group-006022-5065960997bd`
Grouped report: `Docs/researches/groups/group-006022-5065960997bd_research.md`

## `sources/llvm-project/clang/test/ParserOpenACC/parse-wait-clause.c`
Purpose: validates `wait` as a clause on constructs like `parallel`, covering empty/malformed argument lists, `devnum:`/`queues:` tagged forms, and integer-type checking for queue expressions. Integration role: separate from the standalone `wait` directive test, so it locks construct-clause parsing behavior. Risks/study notes: same surface syntax is reused in multiple forms; this file shows which diagnostics are clause-specific (`OpenACC clause 'wait' requires...`).
