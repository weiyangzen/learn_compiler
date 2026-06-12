# Research: sources/llvm-project/lldb/test/Shell/Subprocess/Inputs/fork.cpp

## Purpose
This program is a subprocess-control test target for fork, vfork, clone, exec, breakpoints, and watchpoints in LLDB.

## Important APIs/Data Structures
It uses POSIX process APIs: `pipe`, `read`, `write`, `close`, `waitpid`, `execl`, `_exit`, optional `clone`, optional `TEST_FORK`, and assertions. Globals include `g_val`, `parent_done`, and `parent_done_str`.

## Control Flow
The initial process creates a pipe, forks/clones a child, closes unused pipe ends, runs `parent_func`, signals the child, waits for it, and exits. The child closes its write end, waits unless vfork rules require post-exec synchronization, runs `child_func`, mutates `g_val`, execs the same program, and the exec'd child exits after printing.

## Dependencies
It depends on Unix process headers and optional Linux `clone` support. Test macros select fork family behavior.

## Integration Points
LLDB subprocess tests set breakpoints on `parent_func` and `child_func`, observe exec transitions, and validate debugger behavior across process boundaries.

## Risks
vfork has strict memory and synchronization constraints; the code deliberately restores `g_val`. Platform differences in `clone`, wait flags, and scheduling can affect determinism.

## Test and Build Signals
Signals are successful build under selected macros, printed parent/exec-child messages, child exit status zero, and LLDB observing expected parent/child stops.
