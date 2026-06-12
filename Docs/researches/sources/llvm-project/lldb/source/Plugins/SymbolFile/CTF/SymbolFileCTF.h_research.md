# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/CTF/SymbolFileCTF.h

## Purpose
Declares the CTF symbol-file plugin interface, raw CTF layout structures, type creation helpers, and caches used by the implementation.

## Important APIs/data structures
`SymbolFileCTF` derives from `SymbolFileCommon` and overrides LLDB symbol-file APIs for ability calculation, object initialization, compile unit parsing, type/function/global-variable parsing and lookup, symbol-context resolution, and type completion. Private raw-format structs include `ctf_preamble_t`, `ctf_header_t`, `ctf_type_t`, and `ctf_stype_t`. Private enums define CTF flags, integer encodings, and type kinds. Caches include `m_data`, `m_body_offset`, `m_ast`, `m_comp_unit_sp`, `m_header`, `m_ctf_types`, `m_types`, `m_compiler_types`, `m_functions`, and `m_variables`.

## Control flow
The class exposes `ParseHeader` as the initial gate for ability detection and later parsing. Type parsing uses `ParseType`, then dispatches to `CreateInteger`, `CreateModifier`, `CreateTypedef`, `CreateArray`, `CreateEnum`, `CreateFunction`, `CreateRecord`, or `CreateForward`. Lookup APIs lazily call parsing routines before walking cached types, functions, or variables.

## Dependencies
The header depends on `CTFTypes.h`, LLDB `CompileUnit` and `SymbolFile` APIs, standard containers, and optional values. It forward-uses `TypeSystemClang`, `DataExtractor`, LLDB type/function/variable smart pointers, and compiler type concepts from included LLDB headers.

## Integration points
The class is the public contract used by LLDB's plugin manager and symbol vendor. It also integrates with Clang type creation through `m_ast` and maps incomplete compiler types back to parsed `CTFRecord` objects for completion.

## Risks
`CalculateNumCompileUnits` returns zero while `ParseCompileUnitAtIndex(0)` can return the synthetic compile unit, so callers must follow the surrounding LLDB behavior carefully. Many debug features are not implemented: line tables, macros, support files, imports, and blocks. State is lazy and mutable, so implementation locking matters when invoked from symbol queries.

## Test/build signals
Compilation verifies virtual method signatures and raw CTF structure helpers. Runtime validation should show `CalculateAbilities` returns `VariableTypes | Functions | GlobalVariables` only after a valid CTF header, and repeated parse/lookup calls should reuse caches without duplicating functions or variables.
