# Research: sources/llvm-project/clang/test/Sema/tls.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/tls.c`
- Purpose: target-support matrix test for plain `__thread`.
- Important symbols/configuration: only `__thread int x;`; behavior is entirely in the RUN lines.
- Dependencies/integration: Linux, Darwin pre/post-10.7, Windows, OpenBSD, and Haiku triples.
- Risks/study notes: pure target-capability coverage; if TLS availability tables change, this is where failures show first.
