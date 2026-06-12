# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_libignore.cpp

## Purpose
This file implements dynamic-library suppression tracking for supported POSIX-like targets. It lets sanitizer interceptors ignore calls originating from configured libraries and optionally treat non-instrumented modules as ignorable.

## Important APIs/Data Structures
- `LibIgnore::AddIgnoredLibrary`
- `LibIgnore::OnLibraryLoaded`
- `LibIgnore::OnLibraryUnloaded`
- Internal use of `ListOfModules`, executable ranges, suppression templates, and atomic range counters

## Control Flow
- `AddIgnoredLibrary` stores a suppression template and initializes unloaded state
- `OnLibraryLoaded` optionally resolves symlink targets, scans current modules, matches templates against executable ranges, and either loads or unloads tracked ignore ranges
- If `track_instrumented_libs_` is enabled, the same scan also appends executable ranges from instrumented modules to the instrumented-range table
- `OnLibraryUnloaded` simply rescans by delegating to `OnLibraryLoaded(nullptr)`

## Dependencies
- `sanitizer_libignore.h`
- `sanitizer_flags.h`
- `sanitizer_posix.h`
- `sanitizer_procmaps.h`

## Integration Points
This implementation feeds `LibIgnore::IsIgnored` and `IsPcInstrumented` from the header. It is typically consulted by interceptor entry points deciding whether to suppress a report based on the caller PC.

## Risks
- The implementation rescans modules on load/unload events and stores fixed-capacity arrays, so scale limits are real.
- A suppression matching multiple libraries is treated as fatal, which is strict but avoids ambiguous ignore behavior.

## Test/Build Signals
- Build gating restricts the code to FreeBSD, Linux, Apple, and NetBSD.
- Runtime diagnostics use `Report`, `VReport`, and `Die()` to surface ambiguous matches or capacity exhaustion immediately.
