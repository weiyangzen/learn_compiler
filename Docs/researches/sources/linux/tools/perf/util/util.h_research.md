# Research: sources/linux/tools/perf/util/util.h

## Purpose
Declares common perf utility globals, filesystem helpers, sysctl helpers, CPU mask formatting, debuginfod setup, chroot filename handling, array reallocation, and endian detection.

## Important APIs/Data Structures
- Primary symbols visible in this file: dirent, strlist, perf_debuginfod, usage(), mkdir_p(), rm_rf(), rm_rf_perf_data(), lsdir_no_dot_filter(), hex_width(), sysctl__max_stack(), sysctl__nmi_watchdog_enabled(), perf_tip(), cpumask_to_cpulist(), print_separator2(), sched_getcpu(), scandirat(), perf_set_singlethreaded(), perf_set_multithreaded().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Consumers include this header for shared helpers and build-time fallbacks such as O_CLOEXEC, sched_getcpu, and scandirat.

## Dependencies
- Direct includes observed in the file: <dirent.h>, <fcntl.h>, <stdbool.h>, <stddef.h>, <linux/compiler.h>, <linux/bitmap.h>, <sys/types.h>, <internal/cpumap.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
A central utility header used across perf util and command code.

## Risks
Global state declarations can couple unrelated modules; the realloc macro evaluates ownership-sensitive arguments and updates array size in place.

## Test/Build Signals
- Compile on libc/platform combinations lacking O_CLOEXEC, sched_getcpu, or scandirat and run utility tests for endian and allocation helpers.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_SCHED_GETCPU_SUPPORT, HAVE_SCANDIRAT_SUPPORT.
