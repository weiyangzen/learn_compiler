# Research: sources/linux/kernel/sched/Makefile

## Purpose
This Makefile controls how the scheduler subtree is compiled. It disables selected instrumentation, sets scheduler-specific compiler flags, and groups scheduler source files into a small number of large compilation units for build efficiency and balanced parallelism.

## Important APIs and Data Structures
- `CONTEXT_ANALYSIS_core.o` and `CONTEXT_ANALYSIS_fair.o` mark scheduler objects for context analysis.
- `ccflags-y` disables `unused-but-set-variable` warnings when supported.
- `KCOV_INSTRUMENT := n` disables KCOV for scheduler code.
- `KCSAN_SANITIZE := n` disables KCSAN sanitization, while `KCSAN_INSTRUMENT_BARRIERS := y` keeps barrier instrumentation.
- `CFLAGS_core.o` conditionally adds profiling and `-fno-omit-frame-pointer`.
- `CFLAGS_build_policy.o` and `CFLAGS_build_utility.o` define `DISABLE_BRANCH_PROFILING` when branch profiling is enabled.
- `obj-y` includes `core.o`, `fair.o`, `build_policy.o`, and `build_utility.o`.

## Control Flow
The build first applies common scheduler flags. If frame-pointer omission is not requested, `core.o` receives `-fno-omit-frame-pointer`. If branch profiling is configured, the two aggregate build units receive a define that keeps branch profiling out of noinstr-sensitive paths. Finally, the scheduler is split into four object targets: two direct large sources and two aggregator sources that include many smaller `.c` files.

## Dependencies
This Makefile depends on kernel Kbuild variables and config symbols such as `CONFIG_SCHED_OMIT_FRAME_POINTER` and `CONFIG_TRACE_BRANCH_PROFILING`. It assumes scheduler source aggregation is handled by `build_policy.c` and `build_utility.c`.

## Integration Points
The file is consumed by Kbuild for `kernel/sched`. Its object list determines which scheduler compilation units are linked into the kernel. Its instrumentation controls affect scheduler observability, race detection noise, and runtime overhead.

## Risks
Disabling KCOV and KCSAN reduces fuzzing and sanitizer visibility for scheduler code, but the comments describe this as intentional to avoid nondeterministic coverage and excessive noise. Aggregated compilation units can hide include-order dependencies and make incremental rebuilds coarser. Branch-profiling defines must remain aligned with noinstr safety requirements.

## Test and Build Signals
Build signals include successful generation of `core.o`, `fair.o`, `build_policy.o`, and `build_utility.o`. Frame-pointer, branch-profiling, KCOV, and KCSAN behavior should be checked through compiler command lines when scheduler instrumentation changes. No standalone runtime tests are defined by this Makefile.
