# Research: sources/llvm-project/lldb/examples/summaries/cocoa/CFBitVector.py

## Purpose

`CFBitVector.py` is an LLDB summary formatter for `CFBitVectorRef` and `CFMutableBitVectorRef`. It renders the stored bits as a grouped string rather than just reporting a count.

## Important APIs and Data Structures

- Utility functions `byte_index()`, `bit_index()`, `get_bit()`, and `grab_array_item_data()` decode bit positions from the backing byte array.
- `CFBitVectorKnown_SummaryProvider` reads count and data pointer fields from known CoreFoundation layouts.
- `CFBitVectorUnknown_SummaryProvider` returns an unable-to-summarize message.
- `GetSummary_Impl()` detects `__CFBitVector` and `__CFMutableBitVector`.
- `CFBitVector_SummaryProvider()` returns the bit string or an error string.

## Control Flow

Known providers read the bit count after `CFRuntimeBase`, then read the byte-array pointer after two `NSUInteger` fields. They iterate bit positions, caching each byte until the next byte boundary, decode bits most-significant-bit first, and insert a space every four bits. Empty vectors return `(empty)`.

## Dependencies

The file depends on LLDB, `ctypes`, Objective-C runtime utilities, formatter metrics, and logging. It uses `sys_params.cfruntime_size`, cached `NSUInteger` and `char *` types, `SBValue.CreateChildAtOffset`, and `SBData.uint8`.

## Integration Points

`__lldb_init_module()` registers summaries for `CFBitVectorRef` and `CFMutableBitVectorRef`. The runtime class detection and metrics integrate with the same Cocoa formatter helpers used by collection formatters.

## Risks

Layout assumptions for count and data pointer are private. `byte_index()` uses `/`, which yields a float in Python 3; `GetPointeeData` expects an integer index, so this can break under Python 3 unless coerced elsewhere. The script prints unknown type names directly, which can pollute debugger output. Very large bit vectors can produce huge summaries.

## Test/Build Signals

Signals include correct output for empty vectors, vectors crossing byte boundaries, and mutable vectors; no Python type errors from byte indexing; successful formatter registration; and graceful summaries for unknown or invalid values.
