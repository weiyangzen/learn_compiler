# Research: sources/llvm-project/clang/test/Driver/darwin-as.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/darwin-as.c`
- Purpose: tests Darwin external assembler invocation details.
- Important config: `-no-integrated-as`, combinations of `-static`/`-dynamic`, target versions, and `-arch armv6`; checks `as` options like `-Q`, `-force_cpusubtype_ALL`, `-static`.
- Integration role: Darwin assembler tool invocation policy.
- Risk/study note: subtle version-dependent behavior (`darwin10` vs `darwin11`) is part of the contract.
