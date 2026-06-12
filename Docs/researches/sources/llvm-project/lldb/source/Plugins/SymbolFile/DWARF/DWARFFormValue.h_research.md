# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFFormValue.h

## Purpose
`DWARFFormValue.h` declares the object used to hold one decoded DWARF attribute form value together with the `DWARFUnit` context needed to interpret it.

## Important APIs/data structures
`DWARFFormValue` stores `const DWARFUnit *m_unit`, `dw_form_t m_form`, and LLVM `DWARFFormValue::ValueType m_value`. Public APIs expose form/value accessors, extraction, skipping, dumping, block data access, fixed-size queries, reference resolution, string/address conversion, data classification, comparison, clearing, and LLVM-style constant accessors.

## Control flow
Callers construct the value with a unit and optionally a form, then call `ExtractValue` against section data. After extraction, typed accessors such as `Unsigned`, `Signed`, `Boolean`, `AsCString`, `Address`, or `Reference` interpret the stored union according to the form. Static helpers allow callers to skip values without constructing full attributes.

## Dependencies
The header includes `DWARFDataExtractor.h`, LLVM `DWARFFormValue.h`, and `<optional>`. It forward declares `DWARFUnit`, `SymbolFileDWARF`, and `DWARFDIE`.

## Integration points
This class is a core component of `DWARFAttributes` and `DWARFDebugInfoEntry` parsing. It also implements methods with LLVM naming conventions so LLVM library code can consume LLDB values in selected contexts.

## Risks
The class is context-sensitive: many forms cannot be interpreted without a valid `DWARFUnit`. `ValueType` is a union-like storage object, so callers must respect `m_form` before reading. Mutating `FormRef` or `ValueRef` directly can bypass invariants.

## Test/build signals
Tests should cover all supported forms in `FormIsSupported`, static and instance `SkipValue`, and reference/string/address forms requiring unit state. Build signals include compatibility with LLVM's `DWARFFormValue::ValueType`.
