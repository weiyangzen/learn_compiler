# Research: sources/llvm-project/clang/test/Driver/pseudo-probe.c

Source group: `group-005818-abe4ab909814`
Grouped report: `Docs/researches/groups/group-005818-abe4ab909814_research.md`

## `sources/llvm-project/clang/test/Driver/pseudo-probe.c`
- Purpose: verifies driver forwarding for pseudo-probe profiling flags and Darwin `dsymutil` side effects.
- Important configuration: `-fpseudo-probe-for-profiling` should imply `-funique-internal-linkage-names` unless explicitly disabled; on Darwin, either pseudo-probe or `-fdebug-info-for-profiling` should trigger `dsymutil`.
- Dependencies: `FileCheck`, Darwin target triple checks, `-###` driver output.
- Integration role: guards the profiling toolchain contract across frontend flag selection and Darwin post-link debug-info generation.
- Risks: Darwin pipeline checks are brittle if post-link tool invocation policy changes.
- Study note: this file shows a hidden policy edge: pseudo-probe affects naming stability as well as instrumentation.
