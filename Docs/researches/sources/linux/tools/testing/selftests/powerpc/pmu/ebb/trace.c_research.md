# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/trace.c

## Purpose
Implements the EBB trace-buffer logger and printer used for debugging EBB register, counter, string, and indentation events.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct trace_buffer`, `struct trace_entry`.
- Important functions/entry points: `trace_check_bounds()`, `trace_check_alloc()`, `trace_log_reg()`, `trace_log_counter()`, `trace_log_string()`, `trace_log_indent()`, `trace_log_outdent()`, `trace_print_header()`, `trace_print_reg()`, `trace_print_counter()`, `trace_print_string()`, `trace_print_entry()`, plus additional local helpers.
- Important macros/constants: `BASE_PREFIX`, `PREFIX_DELTA`.

## Control Flow
The usual EBB path initializes a raw event, applies EBB-specific attributes, opens/enables it, programs PMC sample periods, runs a busy or assembly loop, then disables/freezes counters and validates EBB state.

## Dependencies
- Direct includes: `<errno.h>`, `<stdio.h>`, `<stdlib.h>`, `<string.h>`, `<sys/mman.h>`, `"trace.h"`.
- Local dependencies stay within the PowerPC selftest support layer, notably `trace.h`.
- Depends on mmap/mprotect behavior for sample buffers, shared synchronization memory, or protected-page fault tests.

## Integration Points
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.

## Risks
- Stress loops can hang or run long if the expected interrupt/exception condition is lost or unsupported.
- mmap buffer parsing and protected-page tests depend on page size, memory ordering, and correct signal/fault metadata.

## Test/Build Signals
- A useful run signal is nonzero expected EBB count or expected EBB rejection, with clean event close and no unexpected SIGILL/SIGSEGV.
