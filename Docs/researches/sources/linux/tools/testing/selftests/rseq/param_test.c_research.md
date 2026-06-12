# Research: sources/linux/tools/testing/selftests/rseq/param_test.c

## Purpose
This is the main parameterized rseq stress test. It exercises per-CPU spinlocks, increments, linked lists, pointer buffers, memcpy buffers, and optionally membarrier-driven rseq restart behavior under configurable thread counts, repetition counts, delay injection, yielding, sleeping, and signal interruption.

## Important APIs/Data Structures
Global options include `opt_threads`, `opt_reps`, `opt_test`, `opt_mo`, delay `loop_cnt[]`, signal/yield/sleep toggles, and legacy/no-glibc rseq mode. Data structures include `percpu_lock`, `spinlock_test_data`, `inc_test_data`, `percpu_list`, `percpu_buffer`, and `percpu_memcpy_buffer`. It uses rseq primitives including `rseq_cmpeqv_storev()`, `rseq_addv()`, `rseq_cmpnev_storeoffp_load()`, `rseq_cmpeqv_trystorev_storev()`, `rseq_cmpeqv_cmpeqv_storev()`, `rseq_cmpeqv_trymemcpy_storev()`, and, where available, `rseq_offset_deref_addv()`.

## Control Flow
The file parses command-line options, copies delay counters into externally named globals consumed by inline assembly, installs a `SIGUSR1` handler, registers rseq unless disabled, validates CPU/MM-CID availability, and dispatches one selected test mode. Each test initializes per-CPU state, spawns `opt_threads` pthreads, lets workers repeatedly perform an rseq operation on the current CPU shard, joins workers, and validates aggregate counts or sums. Under `TEST_MEMBARRIER`, a manager thread swaps active per-CPU lists and uses expedited rseq membarriers while workers increment through an offset-deref primitive.

## Dependencies
The file depends on pthreads, Linux `membarrier`, scheduler APIs, atomics, signals, poll/sleep/yield calls, syscall wrappers, and `rseq.h`. Architecture-specific injection assembly is selected with preprocessor branches for x86, s390, ARM, ARM64, PPC, MIPS, RISC-V, and OR1K.

## Integration Points
The Makefile builds this source into normal, benchmark, compare-twice, and MM-CID variants. The test is the broadest consumer of the local rseq library and architecture primitive headers. Shell wrappers can pass options to select modes and fault-injection patterns.

## Risks
The test intentionally stresses timing and restart windows, so failures can be workload-sensitive. CPU affinity changes or CPU/MM-CID values outside `CPU_SETSIZE` can invalidate per-CPU arrays. Some coverage is architecture-dependent, especially `rseq_offset_deref_addv()` and membarrier support.

## Test/Build Signals
Successful runs exit zero for the selected mode. Assertions catch lost updates, corrupted per-CPU structures, registration failures, and membarrier consistency failures. Verbose mode reports per-thread abort and signal counts.
