# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stacktrace_sparc.cpp

## Purpose
Implements SPARC-specific fast stack unwinding using register-window conventions.

## Important APIs/Data Structures
- `STACK_BIAS` accounts for 64-bit SPARC stack bias.
- `BufferedStackTrace::UnwindFast` is the SPARC override.

## Control Flow
The unwinder records the starting PC, flushes SPARC register windows to memory, walks from the current frame to align with the requested BP, then follows frame links. It extracts `%o7` from the register window save area, converts it to the next instruction PC, validates low-page and stack bounds, and appends PCs until max depth.

## Dependencies
Depends on SPARC inline assembly (`flushw` or `ta 3`), `GET_CURRENT_FRAME`, stacktrace helpers, and sanitizer common types.

## Integration Points
Compiled only on SPARC and replaces the generic fast unwinder excluded in `sanitizer_stacktrace.cpp`.

## Risks
Register-window flushing and `STACK_BIAS` are architecture-sensitive. The initial search for matching BP is bounded to eight frames, so unusual call chains may unwind poorly.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. SPARC runtime tests should validate fast unwind depth and PCs on 32-bit and 64-bit/SPARCv9 configurations.
