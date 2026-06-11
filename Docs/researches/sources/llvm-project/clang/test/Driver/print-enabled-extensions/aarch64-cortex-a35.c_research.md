# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a35.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-cortex-a35.c`
Purpose: same minimal-style test for `-mcpu=cortex-a35`. The visible output matches `cortex-a34`, so this file mainly verifies the separate CPU name resolves to the same current baseline feature list. Integration role: per-name regression coverage. Risk/study: duplicated goldens can hide opportunities for shared parametrization, but they make name-level breakage obvious.
