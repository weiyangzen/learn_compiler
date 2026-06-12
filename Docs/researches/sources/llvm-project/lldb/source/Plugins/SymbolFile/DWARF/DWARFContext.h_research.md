# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFContext.h

## Purpose
Declares `DWARFContext`, LLDB's container for lazily loaded DWARF section data. It provides a unified interface over main object sections and optional DWO sections and can expose a partial LLVM `DWARFContext`.

## Important APIs/data structures
The class stores `m_main_section_list`, `m_dwo_section_list`, a lazy `m_llvm_context`, and one `SectionData` member per supported debug section. Public accessors cover abbrev, addr, aranges, debug info, line, line string, loc, loclists, macro, ranges, rnglists, str, str offsets, debug types, `isDwo`, and `GetAsLLVM`.

## Control flow
Clients call `getOrLoad*Data` methods instead of reading sections directly. Internally each accessor maps logical DWARF data to a main and/or DWO `SectionType`; the implementation loads the section once and returns a stable extractor reference.

## Dependencies
The header depends on `DWARFDataExtractor`, LLDB `Section`, LLVM `DWARFContext`, LLVM threading primitives, and standard memory/optional types. It is namespaced under the DWARF symbol-file plugin.

## Integration points
`DWARFDebugInfo` consumes the context to parse unit headers and aranges. `DWARFUnit` and form-value code use the loaded section extractors indirectly through symbol-file and unit data paths. `GetAsLLVM` is the bridge for LLVM DWARF helpers that need an LLVM-native context.

## Risks
The class stores raw `SectionList *` pointers and assumes their lifetime exceeds the context. Accessor names are numerous and section-type mapping errors would silently produce empty or wrong extractors. Thread safety is per-section via `once_flag`, but the returned extractor contents are shared.

## Test/build signals
Compile tests should include all accessors. Runtime tests should check that each accessor loads the intended main or DWO section, that repeated calls reuse data, and that `isDwo` changes selection only for sections with DWO equivalents.
