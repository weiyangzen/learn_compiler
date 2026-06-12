# Research: sources/libunwind/tests/test-async-sig.c

## Purpose
Verifies that local unwinding and optional procedure-name lookup remain usable from asynchronous signal handlers across cache policy changes.

## Important APIs/Data Structures
- libunwind APIs: unw_cursor_t, unw_word_t, unw_context_t, unw_getcontext, unw_init_local, unw_get_reg, unw_get_proc_name, unw_step, unw_set_caching_policy, unw_local_addr_space
- local entry points: do_backtrace, sighandler, main
- macros/constants: UNW_LOCAL_ONLY, panic

## Control Flow
A timer-driven signal handler repeatedly calls `do_backtrace`, optionally asks for procedure names, and flips libunwind caching policy at predefined signal counts. The main thread mostly exists to arm the timer and let asynchronous delivery repeatedly re-enter the unwind path under signal pressure.

## Dependencies
- headers: "config.h", "compiler.h", <signal.h>, <stdio.h>, <stdlib.h>, <string.h>, <unistd.h>, <sys/time.h>, <libunwind.h>
- system/library features touched directly: signal, sigaction, backtrace

## Integration Points
- Integration is narrow: this file mainly serves its local translation unit or build step.

## Risks
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.

## Test/Build Signals
- The file emits explicit success/failure strings, so log scraping can distinguish intended regressions from silent exits.
