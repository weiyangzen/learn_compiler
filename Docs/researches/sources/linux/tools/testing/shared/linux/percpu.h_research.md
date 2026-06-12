# Research: sources/linux/tools/testing/shared/linux/percpu.h

## Purpose
Provides simplified per-CPU access macros for single-process userspace tests.

## Important APIs/Data Structures
Defines `DECLARE_PER_CPU`, `DEFINE_PER_CPU`, `__get_cpu_var`, `this_cpu_ptr`, `this_cpu_read`, `this_cpu_xchg`, `this_cpu_cmpxchg`, `per_cpu_ptr`, and `per_cpu`.

## Control Flow
Kernel code using per-CPU variables maps to ordinary globals or direct pointer operations in the test process.

## Dependencies
Relies on compiler builtins for exchange/compare-exchange where used.

## Integration Points
Supports kernel data structures compiled in userspace that reference per-CPU state.

## Risks
Does not model multiple CPUs or preemption; concurrency-sensitive per-CPU behavior is approximated.

## Test/Build Signals
Build success and single-threaded test correctness show the shim is sufficient for current consumers.
