# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSDate.py

## Purpose

`NSDate.py` is an LLDB formatter for `NSDate`, `CFAbsoluteTime`, `NSTimeZone`, and `CFTimeZoneRef`. It converts Cocoa absolute-time representations to Xcode-style date/time strings and extracts time-zone names.

## Important APIs and Data Structures

- Time helpers `mkgmtime()`, `osx_to_python_time()`, `xcode_format_time()`, and `xcode_format_count()` bridge Apple's 2001 epoch to Python time.
- `NSTaggedDate_SummaryProvider`, `NSUntaggedDate_SummaryProvider`, and `NSCalendarDate_SummaryProvider` decode date values from tagged pointers or object storage.
- `NSTimeZoneClass_SummaryProvider` reads a CFString-backed time-zone name.
- `NSUnknownDate_SummaryProvider` falls back to `[object description]`.
- `NSDate_SummaryProvider()`, `NSTimeZone_SummaryProvider()`, and `CFAbsoluteTime_SummaryProvider()` are registered summary entry points.

## Control Flow

The module computes the macOS epoch offset at import time. Runtime detection chooses tagged NSDate handling, untagged NSDate handling, calendar date handling, time-zone handling, or fallback. Tagged dates rebuild a 64-bit payload from runtime info bits and data, then reinterpret it as a double. Untagged providers read a double from fixed offsets. The final date is converted to local time and formatted with `strftime`.

## Dependencies

The file depends on LLDB, `ctypes`, Objective-C runtime utilities, formatter metrics, `struct`, `time`, `datetime`, `CFString`, and logger support. It uses cached double/void pointer types and LLDB `SBValue` data access.

## Integration Points

`__lldb_init_module()` registers the NSDate, CFAbsoluteTime, and time-zone formatters. `NSTimeZoneClass_SummaryProvider` delegates string decoding to `CFString.CFString_SummaryProvider`.

## Risks

Time formatting uses local timezone conversion, so output depends on the debugger host timezone. Tagged NSDate bit reconstruction is runtime-specific. Fixed offsets for NSDate subclasses are private. The sentinel date `-63114076800.0` receives a hard-coded output. Fallback expression evaluation can run target code.

## Test/Build Signals

Signals include correct formatting for tagged and untagged NSDate values, NSCalendarDate offsets, CFAbsoluteTime scalars, the sentinel ancient date, and NSTimeZone names. Registration should succeed and invalid objects should return the documented fallback strings.
