# Research: sources/linux/tools/perf/util/vdso.c

## Purpose
Finds, materializes, caches, and registers vDSO DSOs for machines and threads, including 32-bit/x32 compatibility vDSOs on 64-bit builds.

## Important APIs/Data Structures
- Primary symbols visible in this file: vdso_file, vdso_info, dso, machine__thread_dso_type_maps_cb_args, machine, dso_type, thread, memdup(), machine__exit_vdso(), machine__thread_dso_type_maps_cb(), machine__thread_dso_type(), vdso__do_copy_compat(), vdso__copy_compat(), vdso__create_compat_file(), __machine__addnew_vdso(), __machine__findnew_vdso_compat(), dso__is_vdso().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It copies the current process vDSO or invokes helper readers for compat vDSOs into temp files, detects thread DSO type from maps, finds existing DSOs, adds new vDSO DSOs to the machine, and unlinks temp files at exit.

## Dependencies
- Direct includes observed in the file: <errno.h>, <unistd.h>, <stdio.h>, <string.h>, <sys/types.h>, <sys/stat.h>, <fcntl.h>, <stdlib.h>, <linux/kernel.h>, "vdso.h", "dso.h", <internal/lib.h>, "map.h", "symbol.h", "machine.h", "thread.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Uses machine DSO lists, thread maps, map/dso type detection, symbol loading, find-map.c, and optional perf-read-vdso helpers.

## Risks
Temporary-file lifetime, helper availability, current-process vDSO assumptions, compat type detection, and cleanup paths can affect symbol resolution.

## Test/Build Signals
- Run perf report/script on workloads with vDSO samples, 32-bit compat processes on 64-bit hosts, missing helper binaries, and repeated machine teardown.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_PERF_READ_VDSO32, HAVE_PERF_READ_VDSOX32.
