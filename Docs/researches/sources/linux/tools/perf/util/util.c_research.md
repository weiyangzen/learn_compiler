# Research: sources/linux/tools/perf/util/util.c

## Purpose
Collects broad perf utility functions for sysctls, filesystem cleanup/listing, CPU mask formatting, perf_event attributes, privilege checks, tips, debuginfod, chroot paths, dynamic arrays, and portability fallbacks.

## Important APIs/Data Structures
- Primary symbols visible in this file: stat, dirent, strlist, str_node, strlist_config, perf_set_singlethreaded(), perf_set_multithreaded(), sysctl__max_stack(), sysctl__nmi_watchdog_enabled(), event_attr_init(), mkdir_p(), match_pat(), rm_rf_depth_pat(), unlink(), rmdir(), rm_rf_a_kcore_dir(), kcore_dir_filter(), rm_rf_kcore_dir().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Most helpers are direct wrappers: read sysctls, initialize perf_event_attr, recursively remove paths, scan directories into strlists, convert masks, check capabilities, configure environment, or provide libc fallbacks.

## Dependencies
- Direct includes observed in the file: "perf.h", "util.h", "debug.h", "event.h", <api/fs/fs.h>, <sys/stat.h>, <sys/utsname.h>, <dirent.h>, <fcntl.h>, <inttypes.h>, <signal.h>, <stdio.h>, <stdlib.h>, <string.h>, <errno.h>, <limits.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used widely by commands, event setup, report/stat output, trace metadata, and platform compatibility code.

## Risks
Recursive deletion patterns, mutable cpumask input, global perf_host/perf_guest flags, environment mutation, and fallback syscalls can have broad side effects.

## Test/Build Signals
- Cover rm_rf/rm_rf_perf_data on temporary trees, sysctl fallback paths, cpumask conversion, paranoid checks under capabilities, debuginfod env handling, and realloc growth.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_DEBUGINFOD_SUPPORT, HAVE_SCHED_GETCPU_SUPPORT, HAVE_SCANDIRAT_SUPPORT.
