# Research: sources/llvm-project/clang/test/Analysis/stream-pedantic.c

Source group: `group-005047-113b6c8ceb59`
Grouped report: `Docs/researches/groups/group-005047-113b6c8ceb59_research.md`

## `sources/llvm-project/clang/test/Analysis/stream-pedantic.c`
- Purpose: compares `unix.Stream:Pedantic=false` vs `true` for APIs where failure may leave the stream position indeterminate.
- Important config/symbols: same test body is checked under two verify prefixes; functions include `fwrite`, `fputc`, `fputs`, `fprintf`, `fseek`, `fseeko`, and `fsetpos`.
- Dependencies/integration: pedantic mode expands success/failure modeling to include possible failures even for calls that often succeed in practice, enabling follow-on “might be indeterminate” warnings.
- Risks/study notes: good map of checker precision knobs. When pedantic is off, many return values collapse to guaranteed-success facts; when on, follow-up writes must tolerate the extra failure path.
