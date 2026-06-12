# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSNotification.py

## Purpose

`NSNotification.py` is an LLDB formatter for `NSNotification`. It displays the notification name.

## Important APIs and Data Structures

- `NSConcreteNotification_SummaryProvider` reads the name object pointer from known `NSConcreteNotification` layout.
- `NSNotificationUnknown_SummaryProvider` falls back to evaluating `[notification name]`.
- `GetSummary_Impl()` performs Objective-C runtime class detection.
- `NSNotification_SummaryProvider()` returns the name summary or an error string.
- `CFString.CFString_SummaryProvider` renders the name object.

## Control Flow

Known concrete notifications read an Objective-C `id` one pointer past isa and pass it to the CFString formatter. Unknown values use an expression path and evaluate the `name` accessor. The public provider handles runtime special descriptions, catches failures, and returns `<variable is not NSNotification>` when no name can be obtained.

## Dependencies

The file depends on Objective-C runtime helpers, formatter metrics, `CFString`, `lldb`, and logger support. It uses `SBStream`, `CreateChildAtOffset`, `CreateValueFromExpression`, and cached `id` type information.

## Integration Points

`__lldb_init_module()` registers the provider for `NSNotification`. It relies on `CFString.py` and the shared Cocoa formatter class-detection machinery.

## Risks

The direct offset is tied to `NSConcreteNotification` internals and may not apply to subclasses or future runtimes. Fallback expression evaluation can run target code. If notification names are not NSString-compatible, CFString formatting can fail.

## Test/Build Signals

Signals include correct notification-name display for concrete notifications, expression fallback for subclasses, graceful output for invalid objects, and successful LLDB type-summary registration.
