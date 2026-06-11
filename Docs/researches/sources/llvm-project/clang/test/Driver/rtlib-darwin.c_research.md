# Research: sources/llvm-project/clang/test/Driver/rtlib-darwin.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/rtlib-darwin.c`
- Purpose: checks Darwin runtime-library policy.
- Important configuration: `--rtlib=compiler-rt` and `--rtlib=platform` both resolve to compiler-rt artifacts on Darwin; `--rtlib=libgcc` is rejected.
- Dependencies: explicit `resource_dir` test input, `FileCheck`.
- Integration role: encodes Darwin’s runtime-library contract at the driver level.
- Risks: tiny but important because runtime-lib selection affects linkability and shipped runtimes.
- Study note: this file shows that “platform” is intentionally an alias for compiler-rt on Darwin, not a separate runtime family.
