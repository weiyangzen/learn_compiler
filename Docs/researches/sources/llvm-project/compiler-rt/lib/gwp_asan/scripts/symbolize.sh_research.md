# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/scripts/symbolize.sh

## Purpose
This script post-processes GWP-ASan/libc `backtrace_symbols()`-style report lines into source locations using `addr2line`.

## Important APIs/Data Structures
The script reads stdin line by line, recognizes stack frames with a grep regex, extracts binary name, function name, function-relative offset, and frame number, then uses `nm` and `addr2line`.

## Control Flow
Non-matching lines are echoed unchanged. Matching lines with binary-relative offsets go directly to `addr2line`; function-relative offsets first resolve the function address with `nm`, add the offset, and symbolize the resulting binary offset. If resolution fails, the original line is preserved.

## Dependencies
It depends on Bash plus standard Unix tools: `grep`, `rev`, `cut`, `nm`, `addr2line`, and `printf`.

## Integration Points
It complements `optional/backtrace_linux_libc.cpp`, whose `backtrace_symbols()` output format is not already sanitizer-common symbolized.

## Risks
The parsing is regex/string-tool based and assumes a narrow stack-line format. Shell arithmetic and symbol lookup can fail for stripped binaries, overloaded names, PIE offsets, or unusual `backtrace_symbols()` formatting.

## Test/Build Signals
No build integration is shown in the listed files. Manual use should preserve non-frame lines and produce `addr2line` output for recognized frames.
