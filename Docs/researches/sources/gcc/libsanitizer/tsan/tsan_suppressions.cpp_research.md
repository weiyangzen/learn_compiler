# Research: sources/gcc/libsanitizer/tsan/tsan_suppressions.cpp

## Purpose
Initializes and applies ThreadSanitizer suppressions for races, thread leaks, mutex misuse, signal issues, library-originated reports, and deadlocks.

## Important APIs/Data Structures
- Key APIs/symbols: `__tsan_default_suppressions`, `InitializeSuppressions`, `Suppressions`, `conv`, `IsSuppressed`, `PrintMatchedSuppressions`.
- Build/feature gates: `SANITIZER_GO`, `SANITIZER_WEAK_DEFAULT_IMPL`.

## Control Flow
Startup builds a `SuppressionContext`, loads the user file from `flags()->suppressions`, and adds built-in defaults for known library issues. Runtime queries map `ReportType` to a suppression class and then walk symbolized stack frames or global locations, incrementing hit counts for matched suppressions.

## Dependencies
Visible source dependencies: `"tsan_suppressions.h"`, `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_libc.h"`, `"sanitizer_common/sanitizer_placement_new.h"`, `"sanitizer_common/sanitizer_suppressions.h"`, `"tsan_flags.h"`, `"tsan_mman.h"`, `"tsan_platform.h"`, `"tsan_rtl.h"`. Important compile/runtime gates: `SANITIZER_GO`, `SANITIZER_WEAK_DEFAULT_IMPL`.

## Integration Points
The file is consumed primarily by `tsan_rtl_report.cpp` and depends on `sanitizer_suppressions`, `tsan_flags`, and symbolized report structures. The weak `__tsan_default_suppressions` hook also allows frontends or tests to inject extra defaults.

## Risks
Suppression bugs are high leverage because they can hide real races or flood users with known false positives. The code therefore distinguishes stack and global suppression paths and tracks hits so matched suppressions can be printed for auditability.

## Test/Build Signals
Build success requires the suppression type strings to remain in sync with report categories. Runtime signals are whether expected suppressions fire exactly once, are counted, and can be listed by `PrintMatchedSuppressions`.
