# Research: sources/llvm-project/lldb/examples/summaries/cocoa/CFBinaryHeap.py

## Purpose

`CFBinaryHeap.py` is an LLDB summary formatter example for `CFBinaryHeapRef`. It reports the number of items in a CoreFoundation binary heap.

## Important APIs and Data Structures

- `CFBinaryHeapRef_SummaryProvider` reads the heap count from a known layout at `2 * pointer_size`.
- `CFBinaryHeapUnknown_SummaryProvider` falls back to `CFBinaryHeapGetCount`.
- `GetSummary_Impl()` uses Objective-C runtime class detection plus pointee type-name checks.
- `CFBinaryHeap_SummaryProvider()` formats item counts with singular/plural text.
- `statistics` tracks formatter path and failure metrics.

## Control Flow

After class detection, CoreFoundation objects with pointee type `__CFBinaryHeap` use the direct provider. The direct provider initializes `NSUInteger` in the type cache, creates a child at the count offset, and reads it as unsigned. Unknown cases evaluate a CoreFoundation count expression. The summary masks high bits on 64-bit and formats `@"1 item"` or `@"N items"`.

## Dependencies

The file depends on `lldb`, `ctypes`, Objective-C runtime utilities, formatter metrics, and logger support. It relies on target pointer-size information and LLDB `SBValue` memory/expression APIs.

## Integration Points

`__lldb_init_module()` registers the formatter for `CFBinaryHeapRef`. It is part of the example Cocoa formatter suite and follows the same `GetSummary_Impl`/summary-provider pattern as `CFBag.py`.

## Risks

The count offset and high-bit mask are private implementation assumptions. The comment still mentions CFBag in the mask explanation, suggesting copied logic that may not have been independently validated. Expression fallback can execute target code. Type-name matching may fail for const or typedef variants not listed.

## Test/Build Signals

Signals include correct summaries for empty, one-item, and multi-item heaps; successful registration in LLDB; direct count reads for `__CFBinaryHeap`; and fallback behavior that returns `<variable is not CFBinaryHeap>` when expression evaluation fails.
