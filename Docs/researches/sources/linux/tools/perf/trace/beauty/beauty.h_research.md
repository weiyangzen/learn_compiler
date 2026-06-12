# Research: sources/linux/tools/perf/trace/beauty/beauty.h

## Purpose
This header defines the shared interface for perf trace syscall-argument beautifiers. It provides string-array abstractions, syscall argument context, augmented argument representation, and formatter/parser prototypes used across the trace beauty subsystem.

## Important APIs/data structures
Core structures are `struct strarray`, `struct strarrays`, `struct augmented_arg`, and `struct syscall_arg`. Macros such as `DEFINE_STRARRAY`, `DEFINE_STRARRAY_OFFSET`, and `DEFINE_STRARRAYS` define lookup tables. The header declares generic formatting/parsing helpers including `strarray__scnprintf()`, `strarray__scnprintf_flags()`, `strarrays__scnprintf()`, and many `syscall_arg__scnprintf_*()` functions. It also defines short `SCA_*`, `STUL_*`, and `SCAMV_*` aliases used by syscall format tables.

## Control flow
There is no implementation control flow in this header. It establishes contracts: syscall formatters receive `struct syscall_arg`, inspect `val`, `args`, `idx`, `mask`, `show_string_prefix`, and optional augmented payload, then write text into a caller-provided buffer.

## Dependencies
The header depends on Linux kernel-style types and helpers, `<sys/types.h>`, `<stdbool.h>`, and forward declarations for perf `trace` and `thread` internals.

## Integration points
Every trace beauty `.c` file in this subset includes or relies on this header. Syscall argument tables use the `SCA_*` aliases to choose formatters, while BPF-augmented syscall tracing can supply richer pointer argument contents through `struct augmented_arg`.

## Risks
Because this is a central ABI inside perf trace, changes to `struct syscall_arg` or formatter prototypes affect many generated and handwritten beautifiers. Mask semantics are subtle: formatters can hide irrelevant syscall arguments by setting bits in `arg->mask`, so incorrect masks can suppress useful trace output.

## Test/build signals
Build success across perf trace is the primary signal. Runtime signals include syscall arguments consistently formatted, flags parsed when supported, file descriptors resolved through thread state, and augmented pointer data displayed when available.
