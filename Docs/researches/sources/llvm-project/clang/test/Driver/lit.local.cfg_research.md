# Research: sources/llvm-project/clang/test/Driver/lit.local.cfg

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/lit.local.cfg`
Purpose: local Lit configuration for Driver tests. Important configuration sets accepted suffixes, injects a `%clang_cc1` substitution that intentionally errors in driver tests, adds `%crash_opt`, strips environment variables that would perturb driver behavior, and exposes `lld`/`ppc_linux_default_ieeelongdouble` features; integration role is test-harness normalization. Risk: environment scrubbing is essential, so accidental edits here can destabilize the whole directory.
