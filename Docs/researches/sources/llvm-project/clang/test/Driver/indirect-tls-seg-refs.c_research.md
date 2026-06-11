# Research: sources/llvm-project/clang/test/Driver/indirect-tls-seg-refs.c

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/indirect-tls-seg-refs.c`
Purpose: tests precedence for `-mtls-direct-seg-refs` vs `-mno-tls-direct-seg-refs` on x86_64 Linux. The only symbols are `TLSDIRECT` and `NO-TLSDIRECT` checks against driver output; integration role is correct option folding before cc1. Risk: narrow coverage, but it cleanly pins the precedence rule.
