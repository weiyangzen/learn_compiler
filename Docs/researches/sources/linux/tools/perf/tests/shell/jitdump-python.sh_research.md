# Research: sources/linux/tools/perf/tests/shell/jitdump-python.sh

## Purpose
Tests Python `-Xperf_jit` jitdump integration with perf record, inject, build-id cache, and symbol reporting.

## Important APIs/Data Structures
Sources `lib/setup_python.sh`, uses `${PYTHON} -Xperf_jit`, `/tmp/jit-<pid>.dump`, `/tmp/jitted-<pid>-*.so`, `perf record -k 1 -g --call-graph dwarf`, `perf inject -j`, `perf buildid-cache`, and `perf report -s sym`.

## Control Flow
The script checks Python reports an active stack trampoline, records a stdin Python program with functions `foo/bar/baz`, extracts PID from report output, injects JIT DSOs, adds them to build-id cache, checks for `py::foo/bar/baz:<stdin>` symbols, removes cache entries, and cleans generated files.

## Dependencies
Requires Python with perf JIT support, DWARF callgraph recording, perf inject JIT support, and build-id cache access.

## Integration Points
End-to-end Python JIT symbolization path through perf.

## Risks
Depends on Python runtime support and `/tmp` naming conventions for jitdump/JIT DSOs.

## Test/Build Signals
Exit 2 when Python JIT dump unavailable; exit 1 when no expected symbols are found.
