# Research: sources/libunwind/tests/test-ptrace.c

## Purpose
Primary ptrace-based unwinding harness that forks a traced child, attaches libunwind ptrace accessors, and walks remote frames under several stepping modes.

## Important APIs/Data Structures
- libunwind APIs: unw_addr_space_t, unw_word_t, unw_proc_info_t, unw_cursor_t, unw_init_remote, unw_get_reg, unw_get_proc_name, unw_get_proc_info, unw_step, unw_create_addr_space, unw_set_caching_policy, unw_destroy_addr_space
- local entry points: Copyright, do_backtrace, target_pid_kill, main
- macros/constants: panic

## Control Flow
The harness creates a libunwind ptrace address space, parses flags selecting instruction/syscall/trigger tracing, forks a traced child, then repeatedly waits for stops and calls `do_backtrace` on the remote cursor. Error counting and guard limits prevent endless unwinds or unbounded noisy failure loops.

## Dependencies
- headers: <config.h>, <errno.h>, <fcntl.h>, <libunwind-ptrace.h>, <signal.h>, <stdio.h>, <stdlib.h>, <string.h>, <unistd.h>, <sys/ptrace.h>, <sys/wait.h>
- system/library features touched directly: ptrace, fork, execvpe, execve, kill, signal, backtrace

## Integration Points
- Consumes `_UPT_accessors` and `UPT_info`, so it is the central integration point for the libunwind ptrace backend in this subset.

## Risks
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.
- Tracing logic depends on kernel ptrace semantics and child stop states; regressions often manifest as hangs or misleading unwind failures rather than clean assertions.

## Test/Build Signals
- The file emits explicit success/failure strings, so log scraping can distinguish intended regressions from silent exits.
- Successful completion is primarily signaled by zero exit status.
