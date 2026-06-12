# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_common.cpp

## Purpose

This file implements shared sanitizer runtime utilities that are not platform-specific enough to live elsewhere. It covers global runtime state, mmap failure reporting, path/module string helpers, report summaries, loaded-module bookkeeping, mmap accounting, template matching, cached process names, malloc/free hooks, sleep/debug waiting, and default exported interface hooks.

## Important APIs/Data Structures

Global state includes `SanitizerToolName`, `current_verbosity`, `PageSizeCached`, `NumberOfCPUsCached`, stop-the-world tracer PIDs, and `g_total_mmaped`. Implemented functions include `ReportMmapFailureAndDie`, `ReportMunmapFailureAndDie`, `StripPathPrefix`, `StripModuleName`, `ReportErrorSummary`, `RemoveANSIEscapeSequencesFromString`, `LoadedModule` methods, `IncreaseTotalMmap`, `DecreaseTotalMmap`, `TemplateMatch`, process-name caching helpers, `PrintCmdline`, `RunMallocHooks`, `RunFreeHooks`, sleep helpers, `WaitForDebugger`, and exported weak/default sanitizer interface functions.

## Control Flow

Mmap failure reporters guard against recursion, emit raw failure text when necessary, otherwise report detailed errors, dump the process map outside Go builds, and terminate. `LoadedModule` owns a duplicated module name and an intrusive list of internally allocated address ranges. Hook execution calls the weak single hook first, then up to five installed hook pairs. `TemplateMatch` implements simple `^`, `*`, and `$` matching by temporarily splitting the template string.

## Dependencies

The file includes allocator interface/internal headers, atomics, flags, interface internals, libc wrappers, and placement-new helpers. It depends on platform-provided functions declared in `sanitizer_common.h`, such as binary/process-name reads and process-map dumping.

## Integration Points

Nearly every sanitizer runtime links this file. Allocators call mmap accounting and hooks; report code uses summary and string helpers; symbolization/module code uses `LoadedModule`; public sanitizer interfaces resolve to the weak hook defaults unless overridden.

## Risks

Failure-reporting paths must avoid recursive allocation and reporting. `TemplateMatch` mutates the template buffer temporarily, so callers must provide writable storage. Hook arrays are simple global state with fixed capacity and no locking in the shown implementation. Module range storage uses internal allocation and must be cleared to avoid leaks in repeated initialization tests.

## Test/Build Signals

Useful signals are common sanitizer runtime tests, mmap failure and OOM report tests, allocator hook tests, process-name caching tests, ANSI-stripping tests, module-list tests, and cross-platform builds that supply the OS-specific declarations from `sanitizer_common.h`.
