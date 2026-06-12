# Research: sources/llvm-project/compiler-rt/lib/tsan/analyze_libtsan.sh

## Purpose
Analyzes generated machine code for hot TSan runtime entry points.

## Important APIs/Data Structures
Shell functions and variables include `get_asm`, the hot function `list`, `OBJDUMP_CONTENTS`, and `NM_CONTENTS`.

## Control Flow
Given a TSan-built binary, the script dumps assembly and symbol sizes, extracts each `__tsan_*` function, counts lines, stack references, push/pop/call/load/store/move/shift/compare instructions, and prints one summary line per function.

## Dependencies
Depends on `objdump`, `nm`, `grep`, `awk`, `egrep`, `wc`, `mktemp`, and x86-like assembly patterns used by the checks.

## Integration Points
Feeds `check_analyze.sh`, which enforces code-shape budgets for hot instrumentation hooks.

## Risks
Assembly regexes are fragile across architectures, symbol formats, and backend codegen changes. Temporary output is not cleaned explicitly.

## Test/Build Signals
Test signal is human-readable metric output for `write{1,2,4,8}`, `read{1,2,4,8}`, `func_entry`, and `func_exit`.
