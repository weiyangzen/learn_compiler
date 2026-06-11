# Research: sources/llvm-project/clang/test/Driver/mips-indirect-branch.c

Source group: `group-005813-3ac6d15fb631`
Grouped report: `Docs/researches/groups/group-005813-3ac6d15fb631_research.md`

## `sources/llvm-project/clang/test/Driver/mips-indirect-branch.c`
- Purpose: negative-driver test for `-mindirect-jump=` validation on MIPS.
- Important symbols/configuration: asserts `hazard` is rejected for `mips32`, `micromips`, and `mips16`; also checks unknown value `retopline` produces an “unknown option” error.
- Dependencies: driver diagnostics only, using `not %clang ... -###`.
- Integration role: protects architectural gating and option parsing for MIPS indirect-branch hardening modes.
- Risks: only error paths are covered; no positive acceptance case is present for supported architectures/options.
- Study notes: the diagnostic mentions the effective architecture name, so this also exercises user-facing normalization of mode selection.
