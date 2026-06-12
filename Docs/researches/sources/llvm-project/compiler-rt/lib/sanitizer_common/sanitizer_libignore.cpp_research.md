# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_libignore.cpp

## Purpose
`sanitizer_libignore.cpp` implements dynamic library suppression tracking for platforms with module maps. It lets sanitizer interceptors ignore calls originating from configured libraries or optionally from non-instrumented modules.

## Important APIs/Data Structures
The implementation defines `LibIgnore::AddIgnoredLibrary`, `OnLibraryLoaded`, and `OnLibraryUnloaded`. It operates on `Lib` entries containing templates, resolved names, symlink targets, and range ids, plus ignored and instrumented `LibCodeRange` arrays declared in the header.

## Control Flow
Adding a library records a template under lock. On load, the code optionally resolves symlink targets, scans `ListOfModules`, matches executable ranges against templates or real names, records one ignored range per matched library, and detects ambiguous matches. It also records executable ranges for instrumented modules when tracking is enabled. Unload is handled by rescanning with no new library name and marking missing ranges unloaded.

## Dependencies
The file is compiled on FreeBSD, Linux, Apple, and NetBSD. It includes `sanitizer_libignore.h`, `sanitizer_flags.h`, `sanitizer_posix.h`, and `sanitizer_procmaps.h`, and uses `TemplateMatch`, `ListOfModules`, `internal_readlink`, atomics, reports, and locks.

## Integration Points
Interceptors can ask `LibIgnore::IsIgnored` to decide whether a PC should bypass sanitizer handling. Suppression configuration feeds `AddIgnoredLibrary`, and dynamic loader callbacks should call load/unload methods.

## Risks
The ignored and instrumented range arrays have fixed capacities. A suppression template matching two loaded libraries is fatal. Module rescans must stay synchronized with loader events to avoid stale range decisions. Symlink handling only records real names for matching templates.

## Test/Build Signals
Tests should cover template matching, symlink target matching, duplicate-match fatal diagnostics, unload invalidation, instrumented-module tracking, and fast `IsIgnored` queries during interceptor execution.
