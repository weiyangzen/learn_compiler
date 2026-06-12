# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSData.py

## Purpose

`NSData.py` is an LLDB formatter for `NSData`, `CFDataRef`, and `CFMutableDataRef`. It reports the byte length of data objects.

## Important APIs and Data Structures

- `NSConcreteData_SummaryProvider` reads length from known NSData/CFData layouts.
- `NSDataUnknown_SummaryProvider` falls back to evaluating `[object length]`.
- `GetSummary_Impl()` recognizes `NSConcreteData`, `NSConcreteMutableData`, and `__NSCFData`.
- `NSData_SummaryProvider()` formats Foundation summaries as `N bytes`.
- `NSData_SummaryProvider2()` formats CoreFoundation summaries as quoted Xcode-style strings.

## Control Flow

After runtime class detection, known data classes read a `NSUInteger` count at `2 * pointer_size`, accounting for isa plus flags/padding. Unknown values evaluate an Objective-C length expression. The summary providers catch failures, handle special runtime descriptions, and format singular/plural byte text.

## Dependencies

The file depends on `lldb`, `ctypes`, Objective-C runtime utilities, formatter metrics, and logger support. It uses cached `NSUInteger` basic types and LLDB expression/value creation APIs.

## Integration Points

`__lldb_init_module()` registers summaries for `NSData`, `CFDataRef`, and `CFMutableDataRef`. The provider participates in the shared Cocoa metrics/logging framework.

## Risks

The direct offset is private layout knowledge. Fallback expression evaluation can execute target code. The known-class list may miss newer NSData subclasses. Several broad exception handlers collapse distinct failures into generic messages, reducing diagnostic precision.

## Test/Build Signals

Signals include correct `0 bytes`, `1 byte`, and plural summaries for NSData and CFData, no code execution for known concrete classes, graceful invalid-pointer messages from runtime wrappers, and registration commands succeeding.
