# Research: sources/llvm-project/clang/test/CodeGen/cfi-check-fail2.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail2.c`
- Purpose: O0 counterpart of the previous test for `cfi-vcall`-only mode, plus an ignorelist regression check.
- Important symbols/configuration: second `RUN:` creates a temporary ignorelist `src:*` and verifies generated helpers are unchanged.
- Dependencies/integration: same helper structure as above, but in unoptimized IR with allocas and explicit branches; confirms ignorelists do not suppress synthesized cross-DSO CFI runtime entrypoints.
- Risks/study notes: the ignorelist note is the main integration insight; this file exists to prevent accidental frontend filtering of mandatory ABI/runtime support code.
