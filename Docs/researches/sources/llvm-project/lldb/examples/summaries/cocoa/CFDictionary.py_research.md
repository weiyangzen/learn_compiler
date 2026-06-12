# Research: sources/llvm-project/lldb/examples/summaries/cocoa/CFDictionary.py

## Purpose

`CFDictionary.py` is an LLDB example formatter for `NSDictionary`, `CFDictionaryRef`, and `CFMutableDictionaryRef`. It reports the number of key/value pairs or entries.

## Important APIs and Data Structures

- `NSCFDictionary_SummaryProvider`, `NSDictionaryI_SummaryProvider`, and `NSDictionaryM_SummaryProvider` read counts from known class layouts.
- `NSDictionaryUnknown_SummaryProvider` falls back to evaluating `[object count]`.
- `GetSummary_Impl()` dispatches based on Objective-C class name.
- `CFDictionary_SummaryProvider()` formats Foundation dictionary summaries.
- `CFDictionary_SummaryProvider2()` formats CoreFoundation dictionary summaries with Xcode-style quoted output.
- `statistics` tracks direct-read and fallback paths.

## Control Flow

Class detection chooses `__NSCFDictionary`, `__NSDictionaryI`, `__NSDictionaryM`, or unknown handling. Known providers initialize `NSUInteger` in the type cache, compute offsets, and read the count child. Immutable and mutable NSDictionary providers mask high bits that encode capacity-related data. CoreFoundation summaries apply an additional 64-bit mask before formatting.

## Dependencies

The file depends on `lldb`, `ctypes`, Objective-C runtime helpers, formatter metrics, and logger support. It uses target pointer size, 32/64-bit type selection, `CreateChildAtOffset`, and expression evaluation.

## Integration Points

`__lldb_init_module()` registers `CFDictionary_SummaryProvider` for `NSDictionary` and `CFDictionary_SummaryProvider2` for `CFDictionaryRef`/`CFMutableDictionaryRef`. It shares the Cocoa formatter runtime-detection mechanism.

## Risks

Count offsets and bit masks are empirical private-layout knowledge. Unknown fallback runs Objective-C code in the debuggee. Class-name dispatch may miss newer concrete dictionary classes. Masking errors can misreport large counts or capacity-encoded values.

## Test/Build Signals

Signals include correct singular/plural summaries for NSDictionary and CFDictionary, correct counts for immutable and mutable dictionaries, no target-code execution for known classes, and graceful fallback/error strings for invalid objects.
