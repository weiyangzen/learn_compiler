# Research: sources/llvm-project/clang/test/Parser/pragma-fenv_access-ms.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-fenv_access-ms.c`
- Purpose: Microsoft-style `#pragma fenv_access` syntax and scope restrictions.
- Key details: accepts `(on)`/`(off)`; warns on missing parens, malformed bodies, extra trailing tokens; inside a function it is only legal at compound-statement start.
- Integration/risk/study notes: pragma parser plus placement rules.
