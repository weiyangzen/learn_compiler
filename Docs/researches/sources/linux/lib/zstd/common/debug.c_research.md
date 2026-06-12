# Research: sources/linux/lib/zstd/common/debug.c

## Purpose
`debug.c` hosts the optional global Zstd debug verbosity variable used by `DEBUGLOG()` and `RAWLOG()` when runtime tracing is compiled in.

## Important APIs/Data Structures
- Defines `int g_debuglevel = DEBUGLEVEL;` only when `DEBUGLEVEL >= 2`.
- No functions are defined.

## Control Flow
There is no runtime control flow. The preprocessor either emits the global variable or leaves the translation unit effectively empty for kernel builds.

## Dependencies
It includes `debug.h`, which controls `DEBUGLEVEL` and declares `g_debuglevel` under the same condition.

## Integration Points
When tracing is enabled, all Zstd code including `debug.h` can read or modify `g_debuglevel` to adjust verbosity dynamically. The Makefile includes this object in `zstd_common-y`.

## Risks
The variable is explicitly not thread-safe; changing it affects the whole process/kernel context. Empty-translation-unit handling differs between userspace upstream and the Linux kernel comments.

## Test/Build Signals
Build with default `DEBUGLEVEL=0` and with `DEBUGLEVEL>=2`. A debug build should link exactly one `g_debuglevel` definition and allow `DEBUGLOG()` output gating.
