# Research: sources/llvm-project/lldb/examples/summaries/cocoa/CFBag.py

## Purpose

`CFBag.py` is an LLDB example summary formatter for `CFBagRef` and `CFMutableBagRef`. It reports the number of values in a CoreFoundation bag.

## Important APIs and Data Structures

- `CFBagRef_SummaryProvider` reads the count from known `__CFBag` layouts.
- `CFBagUnknown_SummaryProvider` falls back to evaluating `CFBagGetCount`.
- `GetSummary_Impl()` performs Objective-C/CoreFoundation class detection and pointer-type validation.
- `CFBag_SummaryProvider()` formats counts as `@"N values"`.
- `statistics` records invalid pointer/isa, unknown-class, and code-not-run metrics.

## Control Flow

The provider first asks Objective-C runtime utilities to classify the value. For CoreFoundation types, it checks the pointee type name for `__CFBag` or `const struct __CFBag`, then reads the count at offset `20` on 64-bit or `12` on 32-bit. Unknown cases use `CFBagGetCount` expression evaluation. The final summary masks high bits on 64-bit before formatting.

## Dependencies

The script depends on LLDB Python APIs, Objective-C runtime utilities, formatter metrics, and logger support. It needs `sys_params.is_64_bit`, `types_cache.NSUInteger`, and `SBValue.CreateChildAtOffset`/`CreateValueFromExpression`.

## Integration Points

`__lldb_init_module()` registers `CFBag_SummaryProvider` for `CFBagRef` and `CFMutableBagRef`. The formatter works inside LLDB's Cocoa formatter ecosystem and shares runtime detection behavior with other files in this directory.

## Risks

The count offset and 64-bit mask are empirical private-layout assumptions. Fallback expression evaluation requires the target to be in a state where calling `CFBagGetCount` is valid. Type-name checks can miss typedef or ABI variants. If count bits change, summaries can silently be wrong.

## Test/Build Signals

Signals include correct summaries for empty, single-value, and multi-value bags, direct-read metrics for known `__CFBag` objects, expression fallback for unknown wrappers, and stable behavior on both 32-bit and 64-bit targets where supported.
