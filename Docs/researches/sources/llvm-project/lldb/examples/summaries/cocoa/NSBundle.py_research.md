# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSBundle.py

## Purpose

`NSBundle.py` is an LLDB summary formatter for `NSBundle`. It displays the bundle path string.

## Important APIs and Data Structures

- `NSBundleKnown_SummaryProvider` reads an internal NSString pointer from known `NSBundle` layout.
- `NSBundleUnknown_SummaryProvider` falls back to evaluating `[bundle bundlePath]`.
- `GetSummary_Impl()` dispatches based on Objective-C class name.
- `NSBundle_SummaryProvider()` handles runtime special situations and returns the path summary.
- `statistics` tracks invalid pointers, unknown classes, and direct-read behavior.

## Control Flow

Runtime class detection selects the known provider only for class name `NSBundle`. That provider caches `NSString *`, reads the field at `5 * pointer_size`, and returns its summary if non-empty. If the direct pointer does not produce a string, it records an unknown pointer metric and delegates to the fallback provider. Unknown providers evaluate `bundlePath`.

## Dependencies

The script depends on LLDB, `ctypes`, Objective-C runtime utilities, formatter metrics, `NSURL`, and formatter logging. The imported `NSURL` is not used directly in the inspected code, but the provider needs NSString type lookup and expression evaluation.

## Integration Points

`__lldb_init_module()` registers `NSBundle_SummaryProvider` for `NSBundle`. It is part of the Cocoa formatter examples and follows the same runtime-detection/error-wrapper pattern.

## Risks

The direct offset assumes a private NSBundle layout and may fail for main bundles or OS changes. The fallback runs target Objective-C code. The `NSURL` import can fail if the formatter package layout does not include that module. Class-name dispatch may miss subclasses.

## Test/Build Signals

Signals include successful import, summary registration, expected path strings for regular bundles, fallback behavior for `[NSBundle mainBundle]` or unusual layouts, and clear `<variable is not NSBundle>` output when expression evaluation fails.
