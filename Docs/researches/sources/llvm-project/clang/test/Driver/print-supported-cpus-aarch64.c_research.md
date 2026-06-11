# Research: sources/llvm-project/clang/test/Driver/print-supported-cpus-aarch64.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-supported-cpus-aarch64.c`
Purpose: verifies `--print-supported-cpus` on Apple AArch64 targets. Important symbols are the printed CPU names and aliases (`apple-a7` through `apple-a19`, `apple-m1` through `apple-m5`, watch `apple-s*`), plus the absence of `apple-latest`. Integration role: user-facing discoverability regression for CPU databases. Risk/study note: this will churn whenever the supported Apple CPU list changes.
