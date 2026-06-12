# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSIndexSet.py

## Purpose

`NSIndexSet.py` is an LLDB formatter for `NSIndexSet` and `NSMutableIndexSet`. It reports the number of indexes contained in the set.

## Important APIs and Data Structures

- `NSIndexSetClass_SummaryProvider` decodes known compact and multi-range internal layouts.
- `NSIndexSetUnknown_SummaryProvider` falls back to evaluating `[indexSet count]`.
- `GetSummary_Impl()` dispatches on `NSIndexSet` and `NSMutableIndexSet`.
- `NSIndexSet_SummaryProvider()` formats counts with singular/plural text.
- Cached types include `NSUInteger` and `uint32`.

## Control Flow

The known provider reads a mode word one pointer past isa. Bit `0x01` means empty, bit `0x02` means single-range mode, and all other non-empty cases are treated as multi-range. Single-range counts are read at `3 * pointer_size`. Multi-range counts are read through a pointer at `2 * pointer_size`, then another `2 * pointer_size` into that structure.

## Dependencies

The file depends on LLDB, `ctypes`, Objective-C runtime helpers, formatter metrics, and logging. It uses target 32/64-bit parameters, cached integer types, child-at-offset reads, and expression fallback.

## Integration Points

`__lldb_init_module()` registers the provider for `NSIndexSet` and `NSMutableIndexSet`. It participates in the shared Cocoa formatter runtime/metrics system.

## Risks

The mode bits and offsets are undocumented implementation details. Multi-range pointer reads can fail or misread if the layout changes. Fallback expression evaluation can execute target code. The mode-word masking is architecture-sensitive.

## Test/Build Signals

Signals include correct summaries for empty sets, one-range sets, multi-range sets, mutable sets, and invalid values. Direct-read metrics should be hit for known classes, and expression fallback should return `<variable is not NSIndexSet>` on failure.
