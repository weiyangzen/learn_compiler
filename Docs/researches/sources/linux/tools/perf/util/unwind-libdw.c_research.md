# Research: sources/linux/tools/perf/util/unwind-libdw.c

## Purpose
Implements DWARF unwinding through elfutils libdwfl.

## Important APIs/Data Structures
- Primary symbols visible in this file: dwfl_ui_thread_info, unwind_info, dso, addr_location, unwind_entry, stack_dump, regs_dump, thread, perf_sample, maps, machine, __find_debuginfo(), libdw__invalidate_dwfl(), __report_module(), report_module(), entry(), next_thread(), dwfl_pid().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It reports mapped modules to Dwfl, reads memory/registers from perf samples and DSOs, sets initial registers, walks frames, and invokes unwind callbacks up to max_stack.

## Dependencies
- Direct includes observed in the file: <linux/compiler.h>, <elfutils/libdw.h>, <elfutils/libdwfl.h>, <inttypes.h>, <errno.h>, "debug.h", "dso.h", <dwarf-regs.h>, "unwind.h", "unwind-libdw.h", "machine.h", "map.h", "symbol.h", "thread.h", <linux/types.h>, <linux/zalloc.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Uses machine, thread, maps, DSOs, symbols, perf_regs, and callchain code when HAVE_LIBDW_SUPPORT is enabled.

## Risks
Module lifetime, debuginfo lookup, register mapping, memory reads across DSOs, and best-effort error suppression can affect callchain quality.

## Test/Build Signals
- Build with libdw and run DWARF callchain capture on binaries with/without debuginfo, JIT/vdso mappings, and truncated user stacks.
