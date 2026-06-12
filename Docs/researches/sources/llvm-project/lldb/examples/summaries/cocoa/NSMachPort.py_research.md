# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSMachPort.py

## Purpose

`NSMachPort.py` is an LLDB formatter for `NSMachPort`. It displays the Mach port number.

## Important APIs and Data Structures

- `NSMachPortKnown_SummaryProvider` reads the port value from known object layout.
- `NSMachPortUnknown_SummaryProvider` falls back to evaluating `[port machPort]`.
- `GetSummary_Impl()` selects a provider based on class name.
- `NSMachPort_SummaryProvider()` formats the final `mach port: N` string.
- `statistics` tracks formatter path and class-detection issues.

## Control Flow

Runtime detection selects the known provider for class name `NSMachPort`. That provider chooses offset `20` on 64-bit or `12` on 32-bit, reads an unsigned integer, and returns it. Unknown providers evaluate the Objective-C `machPort` accessor. The summary provider catches failures and handles runtime special-description wrappers.

## Dependencies

The script depends on LLDB, `ctypes`, Objective-C runtime helpers, formatter metrics, and logging. It uses cached `NSUInteger`, `CreateChildAtOffset`, and `CreateValueFromExpression`.

## Integration Points

`__lldb_init_module()` registers the formatter for `NSMachPort`. It follows the same provider pattern as other Cocoa object summaries.

## Risks

The direct port offset is private layout knowledge. The unknown string path contains a typo, returning `summay` instead of `summary`, which can raise `NameError` when the fallback returns a string. Expression fallback can execute target code. New subclasses may not match the known class name.

## Test/Build Signals

Signals include correct `mach port: N` output for standard NSMachPort instances, fallback behavior for subclasses, explicit testing of invalid/non-port objects to catch the `summay` typo path, and successful summary registration.
