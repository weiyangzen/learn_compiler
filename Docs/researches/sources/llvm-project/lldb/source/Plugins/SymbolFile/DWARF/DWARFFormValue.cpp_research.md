# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFFormValue.cpp

## Purpose
`DWARFFormValue.cpp` implements LLDB's wrapper around raw DWARF attribute form values. It knows how to extract, skip, dump, interpret, and resolve values for many DWARF forms, including indexed strings, indexed addresses, DIE references, and block forms.

## Important APIs/data structures
Key methods include `Clear`, `ExtractValue`, `GetFixedSize`, `SkipValue`, `Dump`, `AsCString`, `Address`, `ReferencedUnitAndOffset`, `Reference`, `BlockData`, `IsBlockForm`, `IsDataForm`, `FormIsSupported`, `getAsUnsignedConstant`, and `getAsSignedConstant`. The static `g_form_sizes` table records fixed sizes for forms whose byte size is independent of unit state.

## Control flow
`ExtractValue` switches on `m_form`, reads the proper primitive from `DWARFDataExtractor`, follows `DW_FORM_indirect`, and for block forms records a data pointer after reading the block length. `SkipValue` mirrors extraction without storing data and recursively handles indirect forms. `Dump` prints form-specific representations, including addresses, data blocks, references, and strings.

String resolution flows through `AsCString`: inline strings return `m_value.cstr`, `DW_FORM_strp` reads `.debug_str`, `DW_FORM_line_strp` reads `.debug_line_str`, and `strx` or GNU string-index forms use `DWARFUnit::GetStringOffsetSectionItem`. `Address` resolves `addrx` forms through `.debug_addr` using the unit's address base. Reference resolution distinguishes unit-relative references, absolute `DW_FORM_ref_addr`, and type-unit signatures.

## Dependencies
The file depends on `DWARFFormValue.h`, `DWARFUnit.h`, `DWARFDebugInfo.h`, LLDB `Module`, `ObjectFile`, `Stream`, and LLVM DWARF form constants.

## Integration points
`DWARFDebugInfoEntry` uses this class while extracting attributes. `DWARFUnit` provides form parameters, address/string bases, and reference target lookup. Expression and type parsing rely on block, data, address, and reference conversion correctness.

## Risks
Many paths assert `m_unit` for unit-dependent forms; missing unit context can crash debug builds or misparse release builds. Invalid references report module errors and return null DIEs. Signed conversion for fixed-width data depends on correct form-specific sign extension. Unsupported forms cause extraction or skip failure.

## Test/build signals
High-value tests include DWARF32 vs DWARF64 offsets, `DW_FORM_indirect`, `strx`/`addrx`, split-DWARF string offsets, `ref_sig8` type units, out-of-CU references, data constant conversion, and block extraction bounds.
