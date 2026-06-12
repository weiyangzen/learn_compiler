# Research: sources/libunwind/tests/test-coredump-unwind.c

## Purpose
Main libunwind coredump test program that opens a core image through `_UCD` accessors, walks remote frames, and optionally validates a known crashing testcase layout.

## Important APIs/Data Structures
- libunwind APIs: unw_addr_space_t, unw_cursor_t, unw_create_addr_space, unw_init_remote, unw_word_t, unw_get_reg, unw_proc_info_t, unw_get_proc_info, unw_get_proc_name, unw_step, unw_destroy_addr_space
- local entry points: xfunc_die, verror_msg_helper, log_msg, error_msg, error_msg_and_die, perror_msg, perror_msg_and_die, die_out_of_memory, handle_sigsegv, install_sigsegv_handler, main
- macros/constants: _GNU_SOURCE, __USE_GNU, log, TEST_FRAMES, TEST_NAME_LEN

## Control Flow
Startup installs crash diagnostics, builds a coredump address space via `_UCD_create`, initializes a remote cursor, and iterates frame by frame with `unw_get_reg`, `unw_get_proc_info`, `unw_get_proc_name`, and `unw_step`. In `-testcase` mode it records the first four frames and asserts both frame identity and symbol-name expectations before tearing the address space down.

## Dependencies
- headers: "compiler.h", <assert.h>, <ctype.h>, <dirent.h>, <errno.h>, <fcntl.h>, <inttypes.h>, <setjmp.h>, <signal.h>, <stdio.h>, <stdlib.h>, <stdarg.h>, <stddef.h>, <string.h>
- system/library features touched directly: setjmp, signal, sigaction, backtrace, strip

## Integration Points
- Consumes `_UCD_accessors` and `_UCD_create/_UCD_destroy`, so it integrates directly with libunwind coredump backends rather than ordinary local or ptrace accessors.

## Risks
- Signal-based control flow is timing-sensitive and can produce flaky failures when handlers, alternate stacks, or masking semantics differ across libc or kernel versions.
- Memory-mapping and coredump paths are environment-dependent; filesystem policy, coredump configuration, or address-space layout changes can skip or distort the intended scenario.

## Test/Build Signals
- The file emits explicit success/failure strings, so log scraping can distinguish intended regressions from silent exits.
- Successful completion is primarily signaled by zero exit status.
