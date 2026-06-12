# Research: sources/libunwind/src/ptrace/_UPT_resume.c

## Purpose
Continues a traced process after libunwind has staged any desired register state through ptrace. It is the process-control endpoint of the ptrace accessor table.

## Important APIs/Data Structures
Only API is `_UPT_resume(unw_addr_space_t as, unw_cursor_t *c, void *arg)`. Important structure is `struct UPT_info`, which supplies the target PID.

## Control Flow
Selects the host continuation call by feature macro: `PTRACE_CONT` on Linux-style hosts, `PT_CONTINUE` on FreeBSD-style hosts, and only a warning stub for `ttrace`. It does not inspect the cursor itself.

## Dependencies
Depends on `_UPT_internal.h` and host ptrace process-control APIs.

## Integration Points
Installed in `_UPT_accessors` so generic `unw_resume()` can continue a remote process after register staging.

## Risks
Main risk is host-API incompleteness and lack of nuanced stop/signal handling. The `ttrace` path is explicitly unimplemented.

## Test/Build Signals
Build signal is macro-driven. Runtime signal is a successful remote resume cycle on an actually stopped process.
