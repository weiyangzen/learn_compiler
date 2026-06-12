# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_suppressions.cpp

## Purpose
This file initializes and queries ThreadSanitizer suppressions. It maps report types to suppression categories, loads user/default/standard-library suppressions, and prints matched suppression statistics.

## Important APIs/data structures
Key APIs are `InitializeSuppressions`, `Suppressions`, `IsSuppressed(ReportType, ReportStack, ...)`, `IsSuppressed(ReportType, ReportLocation, ...)`, and `PrintMatchedSuppressions`. It owns a placement-new `SuppressionContext`, the suppression type table, and standard C++ library suppression strings for non-Go builds.

## Control flow
Initialization constructs `SuppressionContext`, parses the file from `flags()->suppressions`, then parses frontend and built-in suppressions. Querying converts a `ReportType` to a suppression type, scans symbolized stack frame function/file/module or global data name/module, increments hit count on match, and returns the matched PC or address.

## Dependencies
It depends on sanitizer suppression support, TSan flags, memory allocation, platform conditionals, and report data types.

## Integration points
`OutputReport` calls these APIs after symbolizing report elements. Frontends can override `__tsan_default_suppressions`. Matched suppressions are later printed during runtime shutdown or diagnostics.

## Risks
Only suppressable stacks/locations are considered, so callers must set `suppressable` accurately. `ReportType` additions require updating `conv`; the switch intentionally lacks a default for compiler warnings. Built-in suppressions may mask known library races and should remain narrowly scoped.

## Test/build signals
Suppression behavior is indirectly tested by TSan report tests and any lit tests using suppression files. Build signals include non-Go availability of default and standard suppressions.
