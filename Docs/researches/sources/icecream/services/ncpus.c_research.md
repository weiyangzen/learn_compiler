# Research: sources/icecream/services/ncpus.c

## Purpose
`ncpus.c` detects how many CPUs are online on the current machine. Icecream can use that number to size concurrency on clients or daemon workers.

## Important APIs/Data Structures
- `dcc_ncpus(int *ncpus)` is the sole exported function.
- The implementation has platform-specific branches for HP-UX, BSD-family systems including macOS, and a generic `sysconf()` fallback.

## Control Flow
- At compile time the file selects one OS-specific implementation.
- Each branch queries the OS for CPU count, writes the result through `ncpus`, and returns `0` on success.
- Failure paths normalize to at least `1` CPU and return `EXIT_DISTCC_FAILED`.

## Dependencies
- `config.h` and platform headers such as `<sys/sysctl.h>` or `sysconf`.
- `ncpus.h` for the exported declaration.
- `exitcode.h` for failure return values.

## Integration Points
- Any scheduler or daemon startup path can call `dcc_ncpus()` to derive worker limits.
- The header uses `extern "C"` so C++ service code can link against this C implementation.

## Risks
- The file still contains references to `rs_log_error` or a misspelled `have_rs_log_error` path that are not defined in the listed subset, suggesting legacy carryover.
- Unsupported systems fall back to a compile-time warning and runtime failure code.
- CPU count is only a rough proxy for usable parallelism.

## Test/Build Signals
- There is no direct test in the listed subset.
- Cross-platform build coverage matters because large parts of the file are hidden behind preprocessor branches.
