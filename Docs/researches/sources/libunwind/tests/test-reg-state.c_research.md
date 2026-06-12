# Research: sources/libunwind/tests/test-reg-state.c

## Purpose
Exercises `unw_reg_states_iterate` style register-state inspection by collecting callback data while unwinding a locally generated stack.

## Important APIs/Data Structures
- libunwind APIs: unw_word_t, unw_cursor_t, unw_context_t, unw_getcontext, unw_init_local, unw_get_reg, unw_reg_states_iterate, unw_apply_reg_state, unw_step
- local entry points: dwarf_reg_states_callback, do_backtrace, consume_some_stack_space, main
- macros/constants: panic

## Control Flow
Runtime starts in `main` only if that symbol is `main`; otherwise the file exports helper entry points. The logic is straightforward and mostly linear around the listed functions: dwarf_reg_states_callback, do_backtrace, consume_some_stack_space, main.

## Dependencies
- headers: "compiler.h", <libunwind.h>, <stdio.h>, <stdlib.h>, <string.h>, <unistd.h>, <sys/mman.h>, <sys/resource.h>
- system/library features touched directly: mmap, munmap, backtrace, nm

## Integration Points
- Integration is narrow: this file mainly serves its local translation unit or build step.

## Risks
- Memory-mapping and coredump paths are environment-dependent; filesystem policy, coredump configuration, or address-space layout changes can skip or distort the intended scenario.

## Test/Build Signals
- The file emits explicit success/failure strings, so log scraping can distinguish intended regressions from silent exits.
- Successful completion is primarily signaled by zero exit status.
