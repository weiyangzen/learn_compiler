# Research: sources/linux/scripts/stackusage

## Purpose
`stackusage` builds the kernel with GCC/Clang stack-usage emission enabled and collects fresh `.su` files into a sorted report.

## Important APIs/Data Structures
The script accepts optional `-o outfile`; otherwise it creates a temp file. It records `now=$(date +%s)`, appends `-fstack-usage` to `KCFLAGS`, and uses `find`, `xargs`, `perl`, and `sort` to normalize report lines.

## Control Flow
It parses options, chooses an output path, runs `make "$@"` with stack-usage flags, finds `.su` files newer than the start timestamp, prefixes source directory names, removes column information, sorts by stack size descending, and prints the output path.

## Dependencies
It depends on POSIX shell, `make`, compiler support for `-fstack-usage`, `find -newermt`, Perl `File::Basename`, `sort`, and `mktemp`.

## Integration Points
Developers run it with normal make arguments, then optionally compare outputs with `stackdelta`.

## Risks
It only collects files newer than the start timestamp, so clock issues or reused artifacts can omit data. `xargs` behavior on an empty file list should be considered when changing the pipeline.

## Test/Build Signals
Success prints `output written to ...` and the report contains tab-separated file/function/size/type rows sorted by stack size.
