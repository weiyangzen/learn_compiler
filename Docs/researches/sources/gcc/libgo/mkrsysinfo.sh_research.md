# Research: sources/gcc/libgo/mkrsysinfo.sh

## Purpose
This script transforms raw compiler-emitted `gen-sysinfo.go` declarations into `runtime`-facing syscall and layout definitions in `tmp-runtime_sysinfo.go`. It keeps only the subset the runtime needs and rewrites problematic system types into stable Go representations.

## Important APIs/Data Structures
The central inputs are `gen-sysinfo.go`, `errno.i`, and environment variables like `GOOS` and `GOARCH`. Important generated structures include `timeval`, `timespec`, `epollevent`, `_C_long`, and fallback constants such as `_EPOLLETpos`, `_MAP_ANON`, and `_MADV_*` values.

## Control Flow
The script writes the package preamble, filters out unsupported or specially handled declarations, rewrites names via long `sed` pipelines, derives `long` size from `___SIZEOF_LONG__`, synthesizes typed wrappers for time structures, conditionally emits epoll layout based on `_epoll_data_offset`, patches AIX 7.1 overflow cases, and finally appends portability fallbacks for mmap and advisory constants.

## Dependencies
It depends on `gen-sysinfo.go` following the shape emitted by gccgo’s `-fdump-go-spec` machinery, plus standard shell tools like `grep`, `sed`, and `expr`. Some branches also depend on host tools such as `oslevel` on AIX.

## Integration Points
The output feeds the libgo runtime, not the `syscall` package. It sits between low-level system-header extraction and runtime code that expects consistent type names and constants even on older or slightly incompatible libc/kernel combinations.

## Risks
This is a text-rewrite pipeline over generated Go declarations, so it is brittle against format changes in `gen-sysinfo.go`. The many fallback constants are pragmatic but can hide platform drift, and special cases like epoll layout or AIX constant rewriting must stay synchronized with real ABI behavior.

## Test/Build Signals
The practical signal is generated output or a successful build step that consumes this script without mismatches.
