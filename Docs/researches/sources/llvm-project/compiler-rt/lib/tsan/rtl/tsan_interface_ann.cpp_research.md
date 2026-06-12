# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interface_ann.cpp

## Purpose
This file implements dynamic annotation APIs used by tests and applications to describe custom synchronization, benign races, ignored regions, custom mutex operations, thread names, and runtime checks such as no mutexes held.

## Important APIs/Data Structures
Key structures are `ScopedAnnotation`, `ExpectRace`, and `DynamicAnnContext`. Public APIs include `AnnotateHappensBefore/After`, RWLock annotations, benign race annotations, ignore read/write/sync annotations, thread name annotation, Valgrind compatibility queries, `__tsan_mutex_*` custom mutex hooks, and `__tsan_check_no_mutexes_held`.

## Control Flow
Most APIs begin with `SCOPED_ANNOTATION`, which honors `flags()->enable_annotations`, enters a TSan function frame, records a current PC, and checks locks on exit. Happens-before/after annotations call `Release` and `Acquire`. Benign race annotations add ranges to a protected linked list; report filtering calls `IsExpectedReport`. Custom mutex pre/post hooks model lock, unlock, signal, and diverted execution while temporarily ignoring runtime synchronization effects.

## Dependencies
The file depends on sanitizer internal definitions, libc helpers, placement new, stacktrace, vector, adaptive delay, flags, memory management, platform, reporting, and the core RTL.

## Integration Points
It provides the implementation behind `tsan_interface_ann.h` and several public annotation symbols historically used by Sanitizers and Chromium/WebKit-style code. It integrates with mutex tracking, report suppression/filtering, thread naming, checked mutex diagnostics, and allocator-backed internal data structures.

## Risks
Many legacy annotation APIs are intentional no-ops; users may assume stronger semantics than implemented. Benign race tracking is global and range-based, so broad ranges can suppress useful reports. Custom mutex hooks require balanced pre/post calls; incorrect client usage can corrupt ignore state or mutex state. Reporting inside signal-sensitive contexts uses alloca and careful locking.

## Test/Build Signals
Tests should cover annotations enabled and disabled, custom mutex lock/unlock paths, benign race suppression hit counts, thread naming in reports, wrong-context mutex diagnostics, and balanced ignore scopes. Build signals include visibility of legacy annotation symbols.
