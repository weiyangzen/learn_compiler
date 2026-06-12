# Research: sources/linux/tools/perf/util/cloexec.c

## Purpose
Detects whether `perf_event_open` supports `PERF_FLAG_FD_CLOEXEC` and exposes the correct flag value for future opens.

## Important APIs/data structures
Exports `perf_event_open_cloexec_flag`. Internal static `flag` defaults to `PERF_FLAG_FD_CLOEXEC`; `perf_flag_probe` performs the kernel probe.

## Control flow
The probe opens a simple software CPU clock event on the current CPU, retrying pid `0` if pid `-1` hits `EACCES`. Success means the flag is supported. If flag open fails, it retries without the flag to distinguish unsupported flags from broader perf_event_open failures, then returns support status.

## Dependencies
Depends on `sys_perf_event_open`, perf event attributes, scheduler CPU lookup, debug warnings, errno, syscall, and close.

## Integration points
Used by lower-level event opening code to request close-on-exec atomically when supported and avoid the flag on older kernels.

## Risks
Probe results are cached globally. Permission failures can make support ambiguous but are treated as non-fatal. Unexpected errors produce warnings and may disable the optimization.

## Test/build signals
Test on kernels with and without `PERF_FLAG_FD_CLOEXEC`, under restricted perf permissions, and with fallback pid behavior.
