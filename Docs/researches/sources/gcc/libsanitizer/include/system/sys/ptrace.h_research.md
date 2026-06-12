# Research: sources/gcc/libsanitizer/include/system/sys/ptrace.h

## Purpose
This wrapper fills in `PTRACE_GETREGSET` for older glibc environments whose `<sys/ptrace.h>` predates that constant.

## Important APIs/data structures
- It first forwards to `#include_next <sys/ptrace.h>`.
- If `PTRACE_GETREGSET` is missing, it defines it as `0x4204`.
- There are no additional functions or types.

## Control flow
The only logic is include-then-conditional-define. Runtime behavior remains entirely in the real `ptrace` API.

## Dependencies
It depends on the system `<sys/ptrace.h>` and the libc version behind it.

## Integration points
This wrapper supports sanitizer code that reads or manipulates register sets via `ptrace`, especially for crash reporting and thread inspection paths that must compile across older libc versions.

## Risks
Like other compatibility constants, this relies on the historical ABI value remaining correct for the environments that lack the macro. If a platform deviated, compile success could mask semantic mismatch.

## Test/build signals
The build signal is portability across glibc vintages. The in-file comment points at the upstream glibc change that motivated the shim, which is the key provenance clue.
