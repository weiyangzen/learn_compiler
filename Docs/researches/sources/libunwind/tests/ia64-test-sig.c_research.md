# Research: sources/libunwind/tests/ia64-test-sig.c

## Purpose
Validates that libunwind can locate a signal frame on IA-64 and patch the interrupted instruction pointer before resuming execution.

## Important APIs/Data Structures
- libunwind APIs: unw_cursor_t, unw_word_t, unw_context_t, unw_getcontext, unw_init_local, unw_init, unw_step, unw_is_signal_frame, unw_get_reg, unw_set_reg, unw_resume
- local entry points: sighandler, doit, main
- macros/constants: panic

## Control Flow
The test deliberately faults in `doit`, enters `sighandler`, finds the interrupted and signal frames with libunwind cursors, patches the saved IP to skip the faulting instruction, and resumes into the original caller with `unw_resume`.

## Dependencies
- headers: <signal.h>, <stdio.h>, <stdlib.h>, <libunwind-ia64.h>
- system/library features touched directly: signal

## Integration Points
- Integration is narrow: this file mainly serves its local translation unit or build step.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.

## Test/Build Signals
- The file emits explicit success/failure strings, so log scraping can distinguish intended regressions from silent exits.
- Successful completion is primarily signaled by zero exit status.
