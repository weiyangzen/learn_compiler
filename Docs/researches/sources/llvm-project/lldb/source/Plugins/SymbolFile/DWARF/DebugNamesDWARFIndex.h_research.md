# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DebugNamesDWARFIndex.h

## Purpose
`DebugNamesDWARFIndex.h` declares the `.debug_names` implementation of `DWARFIndex`. It exposes the standard lookup interface while encapsulating LLVM accelerator-table handling and partial manual fallback.

## Important APIs/data structures
`DebugNamesDWARFIndex` derives from `DWARFIndex`. Public APIs override global, type, namespace, function, Objective-C, query, preload, and dump methods. Private state includes `DWARFDebugInfo &m_debug_info`, owned `DWARFDataExtractor` copies for `.debug_names` and `.debug_str`, `std::unique_ptr<llvm::DWARFDebugNames> m_debug_names_up`, and `ManualDWARFIndex m_fallback`.

Private helpers resolve entries to units or DIEs, detect foreign type units, process entries, compare parent chains, derive query parent contexts, log lookup errors, and collect covered unit/type signatures.

## Control flow
Construction is through static `Create`, not the private constructor. `Preload` delegates to fallback preload because `.debug_names` itself is already extracted at creation. Lookup overrides use accelerator entries first and then call fallback methods.

## Dependencies
The header depends on `DWARFIndex`, `ManualDWARFIndex`, `SymbolFileDWARF`, `ConstString`, LLDB enums, LLVM `DWARFAcceleratorTable`, and `<optional>`.

## Integration points
This class is selected by DWARF symbol-file setup when a usable `.debug_names` section exists. It shares filtering semantics through `DWARFIndex` protected helpers and delegates missing coverage to `ManualDWARFIndex`.

## Risks
LLVM `DWARFDebugNames` holds non-owning data references, so the class must keep `DWARFDataExtractor` members alive. The fallback must be initialized with the correct covered units and signatures to avoid duplicate or missing results.

## Test/build signals
Build tests should verify overrides match `DWARFIndex`. Runtime tests should check creation failure on invalid tables, fallback coverage, parent-chain lookups, and split-DWARF type-unit resolution.
