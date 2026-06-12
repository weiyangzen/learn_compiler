# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupWatchpoint.cpp

## Purpose
This file implements watchpoint option parsing for watch type, byte size, and ignore count.

## Important APIs/Data Structures
The static `g_watch_type` enum maps `read`, `write`, and `read_write` to watchpoint type bits. `g_option_table` defines `--watch`, `--size`, and `--ignore-count`. State includes `watch_type`, `watch_size`, and `watch_count`.

## Control Flow
`SetOptionValue` dispatches by short option. Watch type is parsed with `OptionArgParser::ToOptionEnum`; byte size is parsed as an unsigned integer and must be 1, 2, 4, or 8; ignore count is parsed as an unsigned integer. `OptionParsingStarting` resets to write watchpoints, invalid size, and zero ignore count.

## Dependencies
The implementation depends on `OptionGroupWatchpoint.h`, `OptionArgParser`, `OptionParser`, `Status`, LLDB watchpoint type constants, and LLVM integer parsing.

## Integration Points
Watchpoint set commands use this group to normalize common watchpoint parameters before creating target watchpoints. The watch type enum values become hardware/software watchpoint request flags downstream.

## Risks
Only four byte sizes are accepted; architectures with different watch granularities require additional command or target validation. Prefix enum matching in `ToOptionEnum` can be affected by future enum names. Invalid size default must be handled by callers that infer size from an expression.

## Test/Build Signals
Tests should cover each watch type string, valid sizes, invalid size diagnostics, ignore-count parsing, reset defaults, and command behavior when size is omitted.
