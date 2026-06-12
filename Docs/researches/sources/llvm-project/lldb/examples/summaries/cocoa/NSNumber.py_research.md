# Research: sources/llvm-project/lldb/examples/summaries/cocoa/NSNumber.py

## Purpose

`NSNumber.py` is an LLDB formatter for `NSNumber`, `__NSCFBoolean`, and `__NSCFNumber`. It decodes tagged and heap NSNumber storage into typed scalar summaries.

## Important APIs and Data Structures

- `NSTaggedNumber_SummaryProvider` decodes tagged integer payloads using runtime `info_bits` and data.
- `NSUntaggedNumber_SummaryProvider` reads heap NSNumber type tags and scalar payloads from object memory.
- `NSUnknownNumber_SummaryProvider` falls back to `[number stringValue]`.
- `GetSummary_Impl()` chooses tagged, untagged, or unknown providers through Objective-C runtime detection.
- `NSNumber_SummaryProvider()` returns the final scalar string.
- Cached basic types cover signed/unsigned integer widths plus float and double.

## Control Flow

Known NSNumber classes use tagged-pointer detection first. Tagged values interpret `info_bits` as char, short, int, or long size selectors. Untagged values read a data-type byte one pointer past isa, mask it to five bits, choose an offset and cached type, then format char, short, int, long, float, or double values using `ctypes` and `struct`. Unknown values evaluate `stringValue`.

## Dependencies

The file depends on `lldb`, `ctypes`, Objective-C runtime helpers, formatter metrics, `struct`, and logger support. It uses target system parameters, cached LLDB basic types, `CreateChildAtOffset`, expression evaluation, and tagged-pointer metadata from LLDB runtime utilities.

## Integration Points

`__lldb_init_module()` registers the formatter for `NSNumber`, `__NSCFBoolean`, and `__NSCFNumber`. Other Cocoa formatters can rely on LLDB's normal type-summary dispatch for nested NSNumber values.

## Risks

NSNumber private data-type tags are runtime-specific and the original declared numeric type is not always recoverable. The untagged unknown-data-type branch references `valobj` instead of `self.valobj`, which can raise an exception. The exception handler prints caught exceptions directly, potentially polluting debugger output. Python 3 char/ord handling can be fragile for tagged char paths.

## Test/Build Signals

Signals include correct summaries for tagged small integers, heap char/short/int/long/float/double values, booleans through `__NSCFBoolean`, fallback for unusual subclasses, no direct stdout exception noise, and successful registration commands.
