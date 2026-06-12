# Research: sources/llvm-project/lldb/unittests/Symbol/UnwindPlanTest.cpp

## Purpose
This file tests core `UnwindPlan` row insertion, row lookup by function offset, and plan validity at addresses. It isolates the container and validity semantics from DWARF parsing.

## Important APIs/Data Structures
Important APIs are `UnwindPlan::InsertRow`, `GetRowForFunctionOffset`, `SetPlanValidAddressRanges`, and `PlanValidAtAddress`. `UnwindPlan::Row` is configured with an offset and constant CFA value through `Row::SetOffset` and `CFAValue::SetIsConstant`. The tests also use `Address` and `AddressRange`.

## Control Flow
`make_simple_row` creates a row with a function offset and CFA constant. `InsertRow` verifies that duplicate offsets preserve the first row unless `replace_existing=true`, and that a row at an all-bits offset value can still be inserted and found. `GetRowForFunctionOffset` checks predecessor-style lookup: no row before the first offset, first row through the interval before the second, and second row after its offset. `PlanValidAtAddress` first checks that a plan without CFA rows is invalid, then that any CFA row makes an unbounded plan valid, and finally that explicit address ranges constrain validity.

## Dependencies
The file depends on `lldb/Symbol/UnwindPlan.h`, gtest, and gmock only. It does not require LLDB plugin initialization or object fixtures.

## Integration Points
`UnwindPlan` is the shared representation produced by CFI parsers and architecture plugins and consumed by LLDB stack unwinding. These tests define base row replacement, lookup, and valid-range behavior relied on by higher-level unwind sources.

## Risks
Offset lookup semantics are easy to change accidentally when optimizing row storage. Validity depends both on row content and optional address ranges, so callers can misinterpret an empty range set as invalid even though populated unbounded plans are valid.

## Test/Build Signals
Passing tests show that row replacement is explicit, function-offset lookups return the most recent preceding row, plans require at least one CFA-defining row, and address ranges are half-open as expected.
