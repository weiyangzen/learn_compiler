# Research: sources/linux/lib/raid6/unroll.awk

## Purpose
This AWK filter expands RAID6 template source files by repeating lines containing the `$$` placeholder. It is used to generate unrolled implementations from `.uc` template sources.

## Important APIs/Data Structures
The script expects a variable `N` supplied as `-vN=n`. For each input line, it either prints the line once or repeats it `n` times when the line contains `$$`. During each repetition, it replaces `$$` with the current index, `$#` with `n`, and `$*` with a literal dollar sign.

## Control Flow
The `BEGIN` block coerces `N` to numeric `n`. For each input record, `rep` is set to `n` if `$$` is present, otherwise `1`. The script loops from `0` to `rep - 1`, performs `gsub()` replacements on a temporary copy, and prints the expanded line.

## Dependencies
The script depends only on standard AWK behavior. The RAID6 test Makefile invokes it as `awk -f ../unroll.awk -vN=<unroll> < template.uc > generated.c`.

## Integration Points
It generates files such as `int1.c`, `int2.c`, NEON variants, Altivec variants, and vpermxor variants for the userspace RAID6 test build. The same placeholder convention is part of the RAID6 template source contract.

## Risks
The script validates neither the presence nor the numeric quality of `N`; missing or invalid `N` effectively expands repeated lines zero times. Replacement is purely textual, so template mistakes can silently produce syntactically invalid or semantically wrong C. Lines without `$$` still have `$#` and `$*` transformed once, which template authors must account for.

## Test/Build Signals
Generated RAID6 sources compiling successfully is the main build signal. A quick local signal is that `awk -f unroll.awk -vN=2` on a small template repeats `$$` lines twice and substitutes `$#` with `2`.

