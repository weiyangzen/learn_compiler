# Research: sources/libunwind/src/x86_64/Gos-linux.c

## Purpose
Implements Linux-specific x86_64 signal-frame metadata, `ucontext_t` register address mapping, and `rt_sigreturn` based resume support.

## Important APIs/Data Structures
`tdep_fetch_frame()`, `tdep_cache_frame()`, `tdep_reuse_frame()`, `unw_is_signal_frame()`, `x86_64_r_uc_addr()`, `x86_64_sigreturn()`.

## Control Flow
Marks frames as signal frames when DWARF unwind info advertises `signal_frame`, caches only the signal-context format, and rehydrates `frame_info` plus `sigcontext_addr` when the trace cache reuses a frame. Local resume writes preserved registers back into the saved `ucontext_t` and issues the `SYS_rt_sigreturn` syscall.

## Dependencies
Relies on `libunwind_i.h`, [unwind_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/unwind_i.h), [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h), and Linux syscall numbers.

## Integration Points
Consumed by `Gstep.c`, `Gstash_frame.c`, and `Gtrace.c` through `sigcontext_format` and cached frame metadata. `Los-linux.c` provides the local-only instantiation.

## Risks
The file explicitly treats old manual signal-frame recovery as obsolete and returns `-UNW_EBADFRAME`, so successful unwinding depends on kernel-provided DWARF/vDSO information. Wrong `ucontext_t` offsets or incomplete context copies would break `unw_resume()` from signal handlers.

## Test/Build Signals
Supports Linux-facing tests in `tests/Makefile.am`, especially `Gtest-resume-sig`, `Gtest-trace`, `Gtest-bt`, and `Ltest-init-local-signal`.
