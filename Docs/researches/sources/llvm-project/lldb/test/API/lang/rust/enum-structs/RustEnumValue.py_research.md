# Research: sources/llvm-project/lldb/test/API/lang/rust/enum-structs/RustEnumValue.py

## Purpose
- Helper library to traverse data emitted for Rust enums
- LLDB API test module for Rust behavior in `enum-structs`.

## Important APIs and Data Structures
- Helper methods: `__init__, getAllVariantTypes, _inner, getVariantByIndex, _getDiscriminantValueAsUnsigned, getCurrentVariantIndex, getFields, getCurrentValue`.
- Imports: `lldbsuite.test.lldbtest`.
- Uses LLDB/Python APIs including `lldb.SBValue, GetNumChildren, GetDisplayTypeName, GetChildAtIndex, GetChildMemberWithName, GetType, GetByteSize, lldb.SBError, GetValueAsUnsigned, GetData, GetUnsignedInt8, GetUnsignedInt16`.

## Control Flow
- Control flow is lightweight and centered on helper API calls consumed by neighboring tests.

## Dependencies
- Python dependencies are imported LLDB test modules: `lldbsuite.test.lldbtest`.

## Integration Points
- Located in `sources/llvm-project/lldb/test/API/lang/rust/enum-structs` and discovered by LLDB's API test runner by filename/class naming conventions.

## Risks
- Primary risk is silent drift between fixture behavior and test expectations.

## Test and Build Signals
- File has 69 line(s); generated report is based only on this listed source file.
