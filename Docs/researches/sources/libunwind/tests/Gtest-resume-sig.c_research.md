# Research: sources/libunwind/tests/Gtest-resume-sig.c

## Purpose
Verifies that `unw_resume()` resumes from a signal handler with signal-mask restoration happening at the correct time.

## Important APIs/Data Structures
`sigaction()`, `signal()`, `sigprocmask()`, `kill()`, `unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_get_reg()`, `unw_resume()`.

## Control Flow
The `SIGUSR1` handler blocks `SIGUSR2`, queues it, captures a cursor, steps back to the interrupted `kill()` call, and resumes there. The `SIGUSR2` handler checks that the stack and pending-signal behavior still make sense, proving the resumed context cleared the mask at the right moment.

## Dependencies
Uses libunwind plus POSIX signal APIs; optional IA64 BSP diagnostics appear in verbose mode.

## Integration Points
Built as `Gtest-resume-sig` in `tests/Makefile.am`, with `Gtest-resume-sig-rt.c` reusing the same body as a variant source. `Ltest-resume-sig.c` is the local-only wrapper.

## Risks
This test is very sensitive to signal semantics and to backend signal-return support. The file itself documents that some architectures without proper `sigreturn` support behave differently.

## Test/Build Signals
Direct check target in `Makefile.am` for both generic and local-only libraries.
