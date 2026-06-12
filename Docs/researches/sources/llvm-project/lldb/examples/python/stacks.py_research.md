# Research: sources/llvm-project/lldb/examples/python/stacks.py

## Purpose
`stacks.py` installs an LLDB command named `stack_frames` that estimates stack-frame sizes for all threads and aggregates total size by function name.

## Important APIs and Data Structures
`stack_frames()` is the command callback. It defines a minimal `optparse` parser with a `--verbose` flag, iterates `exe_ctx.process`, and visits `thread.frames`. `frame_info` is a dictionary mapping frame names to cumulative positive frame-size estimates. `__lldb_init_module()` registers the command.

## Control Flow
The command parses arguments, then for each thread tracks the previous frame as `last_frame`. For the first transition it computes the youngest frame size using frame pointer and stack pointer, with special handling when frame 1 has the same frame pointer as frame 0. For later frames, it computes size as the current frame pointer minus the previous frame pointer. Positive sizes are accumulated by function name and printed per frame, followed by the aggregate dictionary.

## Dependencies
The file depends on `lldb`, `optparse`, and `shlex`. It assumes `SBFrame.fp`, `SBFrame.sp`, `SBFrame.idx`, and `SBFrame.name` properties are available and meaningful.

## Integration Points
The command integrates with LLDB's process/thread/frame iteration and command registration through `command script add`.

## Risks
Stack-size estimation via frame pointers is architecture-, ABI-, optimization-, and unwind-info-dependent. Omitted frame pointers, leaf frames, signal frames, or nonstandard stacks can make results misleading. The parser usage string mentions `<PATH>` even though paths are not used. The `--verbose` flag is parsed but unused.

## Test/Build Signals
No tests are included. A smoke test requires a stopped process with multiple frames and frame pointers enabled. Compare output against `bt` and known stack layout; optimized builds may produce zero or negative estimates.
