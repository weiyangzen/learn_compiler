# Research: sources/linux/tools/verification/rv/src/utils.c

## Purpose

`utils.c` implements simple stderr diagnostics for the RV tool.

## Important APIs/Data Structures

`err_msg()`, `debug_msg()`, and global `config_debug` are the key interfaces.

## Control Flow

Both functions format into a fixed stack buffer with `vsnprintf`; `err_msg()` always writes to stderr, while `debug_msg()` returns immediately unless debug is enabled.

## Dependencies

It depends on stdarg, stdio, and `include/utils.h`.

## Integration Points

RV command, trace, and in-kernel monitor code use these functions instead of open-coded stderr formatting.

## Risks

Messages longer than `MAX_MSG_LENGTH` are truncated. No prefixes or errno handling are added automatically.

## Test/Build Signals

Runtime `-v` monitor runs should show debug messages; errors should consistently appear on stderr.
