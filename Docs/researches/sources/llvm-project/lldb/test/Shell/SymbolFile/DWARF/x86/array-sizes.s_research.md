# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/array-sizes.s

## Purpose
This assembly test prevents LLDB from misinterpreting a scalar `DW_AT_count` data-form array size as a DIE reference when the value happens to match a DIE offset.

## Important APIs/Data Structures
The DWARF describes global `X` as an array of `char` with a `DW_TAG_subrange_type` whose `DW_AT_count` is `DW_FORM_data1`. The source comment notes the array was generated from `char X[47]` and hand-modified.

## Control Flow
The object is assembled, linked with `ld.lld`, and passed to `lldb-test symbols`, which should print variable `X` with type `char[56]`.

## Dependencies
It requires `lld`, x86_64 Linux assembly, LLDB symbol dumping, and FileCheck.

## Integration Points
The test targets SymbolFileDWARF array-bound parsing and form-sensitive interpretation of attribute values.

## Risks
Ignoring the DWARF form and treating the count as a reference would produce an incorrect VLA-style or referenced-size interpretation.

## Test and Build Signals
Success is `Variable... name = "X"` with type `char[56]`.
