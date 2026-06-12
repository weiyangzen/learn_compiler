# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/SymbolFileDWARFDwo.cpp

## Purpose
`SymbolFileDWARFDwo.cpp` implements `SymbolFileDWARFDwo`, the `SymbolFileDWARF` variant for split DWARF `.dwo` object files. It gives a DWO file its own debug-section access while sharing type, variable, Objective-C, vendor opcode, and debug-index state with the base DWARF symbol file that referenced it.

## Important APIs/data structures
The constructor accepts a base `SymbolFileDWARF`, a DWO object file, and a file index. It initializes the inherited `SymbolFileDWARF` with the DWO object's section list, records the base symbol file, sets the DWO file index, and primes LLVM's CU index.

Important methods include `GetDWOCompileUnitForHash`, `FindSingleCompileUnit`, `GetDebugInfoSize`, `GetDIE`, and forwarding overrides for vendor DWARF opcodes, DIE/type/variable caches, Objective-C method lookup, unique AST types, definition lookup, complete Objective-C definitions, type systems, global variable lookup, and debug-info cache/error flags.

## Control flow
Compile-unit lookup first asks LLVM's `.debug_cu_index` for a hash match. If an index entry exists, its contribution offset is used to fetch a `DWARFCompileUnit` from `DebugInfo()`. If no CU index is present, the fallback requires exactly one compile unit in the DWO file, then checks its DWO ID against the requested hash.

For DIE lookup, `GetDIE` resolves locally when the `DIERef` file index matches this DWO's file index and delegates to the base symbol file otherwise. Most other operations immediately forward to `GetBaseSymbolFile()`, preserving shared caches and semantics.

## Dependencies
The implementation depends on `SymbolFileDWARFDwo.h`, `SymbolFileDWARF`, `DWARFDebugInfo`, `DWARFCompileUnit`, `DWARFUnit`, LLVM DWARF unit indexes, LLDB `ObjectFile`, `SectionList`, `DWARFExpression`, `RegisterContext`, `Value`, and LLVM casting utilities.

## Integration points
`SymbolFileDWARFDwo` is created by the main DWARF symbol-file logic when split DWARF references are resolved. It integrates with LLVM's DWO CU index, LLDB's DIE reference file-index scheme, shared `SymbolFileDWARF` type caches, and LLDB's vendor DWARF opcode parsing extension points.

## Risks
The fallback path only supports DWO files with exactly one compile unit; multiple compile units without a CU index return no match. The constructor primes the CU index because LLVM parsing is not thread-safe, so removing that eager call could reintroduce concurrency hazards. The class also depends on correct file-index assignment: a bad index causes DIE lookup to search the wrong symbol file.

## Test/build signals
Build signals are normal LLDB DWARF plugin compilation. Runtime signals should include split-DWARF binaries with and without `.debug_cu_index`, DWO files containing type units, concurrent lookups after index priming, cross-file DIE references, and verification that type completion/global lookup state is shared with the base symbol file.
