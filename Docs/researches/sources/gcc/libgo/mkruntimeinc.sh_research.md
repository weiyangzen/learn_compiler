# Research: sources/gcc/libgo/mkruntimeinc.sh

## Purpose
This script derives `tmp-runtime.inc` from `runtime.inc.raw`, trimming or rewriting declarations that should not be re-exported back to C. Its role is to sanitize the runtime interface surface used when translating Go runtime definitions into C-visible headers.

## Important APIs/Data Structures
The important artifacts are the raw include file `runtime.inc.raw`, the temporary filter stages `runtime.inc.tmp2` and `runtime.inc.tmp3`, and pattern lists that remove or keep selected `#define` names and problematic structs like `_Complex_lock`, `_Reader_lock`, `semt`, `boundsError`, and `_FILE`.

## Control Flow
The script deletes stale temp files, filters out broad classes of definitions, appends back selected internal symbols using a keep-list loop, strips entire struct definitions for known-bad types, renames `sigset` to `sigset_go`, marks fields inside `type` structs as `const`, writes the final output, and removes intermediates.

## Dependencies
It depends on shell tools such as `grep`, `sed`, and `mv`, and on `runtime.inc.raw` following the expected textual layout. The script is tightly coupled to names produced by the runtime header generation pipeline.

## Integration Points
Its output participates in the boundary between libgo runtime internals and C-facing declarations. The comments show that it encodes platform-specific quirks from AIX and uclibc-ng as part of header generation.

## Risks
The struct-removal and `sed`-range logic are format sensitive; if the raw file changes shape, declarations could be dropped or retained incorrectly. The script also hard-codes a narrow list of problematic names, so newly introduced conflicts will slip through until someone updates it.

## Test/Build Signals
The practical signal is generated output or a successful build step that consumes this script without mismatches.
