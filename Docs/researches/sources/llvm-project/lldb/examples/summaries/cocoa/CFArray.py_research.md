# Research: sources/llvm-project/lldb/examples/summaries/cocoa/CFArray.py

## Purpose

`CFArray.py` is an example LLDB Cocoa formatter for `NSArray`, `CFArrayRef`, and `CFMutableArrayRef`. It returns an Xcode-style object-count summary and demonstrates synthetic-provider class dispatch.

## Important APIs and Data Structures

- `NSArray_SynthProvider` is the wrapper that detects the concrete Objective-C/CoreFoundation class.
- `NSArrayI_SynthProvider`, `NSArrayM_SynthProvider`, and `NSArrayCF_SynthProvider` read counts directly from known layouts.
- `NSArrayKVC_SynthProvider` falls back to evaluating `[object count]`.
- `CFArray_SummaryProvider()` formats the count as `@"N objects"` or an error string.
- `statistics` tracks invalid pointers, invalid isa values, unknown classes, and code-not-run hits.

## Control Flow

The summary provider constructs `NSArray_SynthProvider`, which checks null pointers, calls Objective-C runtime class detection, and selects a concrete provider based on class names such as `__NSArrayI`, `__NSArrayM`, and `__NSCFArray`. Known providers read the count through `CreateChildAtOffset`; unknown objects use expression evaluation. The summary function catches failures and formats pluralization.

## Dependencies

The script depends on `lldb`, `ctypes`, `lldb.runtime.objc.objc_runtime`, `lldb.formatters.metrics`, and `lldb.formatters.Logger`. It relies on runtime-provided `sys_params` values such as pointer size, CoreFoundation runtime size, and cached integer types.

## Integration Points

`__lldb_init_module()` registers the summary provider for `NSArray`, `CFArrayRef`, and `CFMutableArrayRef`. It integrates with LLDB's Objective-C runtime utilities and formatter metrics system.

## Risks

Known-class offsets are private implementation details and can change across OS releases. Unknown-class fallback runs target code, which may be unsafe or unavailable while stopped. The synthetic-provider name is slightly misleading because only `num_children()` is used for the summary. Invalid pointer handling depends on `SpecialSituation_Description` wrappers from the Objective-C runtime helpers.

## Test/Build Signals

Signals include importing the formatter, `type summary add` registration succeeding, arrays of different mutability displaying correct singular/plural counts, null/uninitialized arrays producing runtime wrapper messages, and metrics reflecting direct-read versus expression fallback paths.
