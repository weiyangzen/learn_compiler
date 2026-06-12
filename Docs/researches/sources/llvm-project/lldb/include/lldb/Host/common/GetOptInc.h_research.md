# Research: sources/llvm-project/lldb/include/lldb/Host/common/GetOptInc.h

## Purpose
Normalizes getopt declarations for platforms that either provide POSIX getopt headers or need LLDB's replacement declarations.

## Important APIs and Data Structures
Defines or imports `struct option`, `getopt`, `getopt_long`, `getopt_long_only`, and the global getopt state variables depending on platform macros.

## Control Flow
Compilation chooses the system header path on capable platforms and the local declaration path on platforms that need compatibility. Command option parsing code can include this header without per-platform preprocessor branches.

## Dependencies
Depends on `lldb-defines.h`, `<getopt.h>`, and `<unistd.h>` when available, plus C linkage expectations for getopt globals.

## Integration Points
Used by LLDB option parsing and command-line tools that need consistent long-option behavior across Unix and Windows-style builds.

## Risks
ABI mismatches in `struct option` or getopt globals can break option parsing at link or runtime. Changes must preserve platform guards and avoid duplicate declarations where libc already provides them.

## Test/Build Signals
Build signals are strongest on Windows and other compatibility configurations, plus command option tests that exercise short, long, and long-only option parsing.
