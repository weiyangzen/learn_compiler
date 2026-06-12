# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/Breakpad/SymbolFileBreakpad.cpp

## Purpose
Implements LLDB's Breakpad symbol-file reader. It turns Breakpad text records into LLDB compile units, functions, line tables, inline blocks, public symbols, and unwind plans.

## Important APIs/data structures
The file defines `SymbolFileBreakpad::LineIterator`, which iterates records across object-file sections of a requested `Record::Kind` and can resume from compact `Bookmark` positions. `SupportFileMap` remaps Breakpad file IDs to compile-unit support-file indices. Plugin APIs include `Initialize`, `Terminate`, `CalculateAbilities`, `CalculateNumCompileUnits`, `ParseCompileUnitAtIndex`, `ParseFunctions`, `ParseLineTable`, `ParseSupportFiles`, `ParseBlocksRecursive`, `ResolveSymbolContext`, `FindFunctions`, `AddSymbols`, `GetParameterStackSize`, `GetUnwindPlan`, and `GetDebugInfoSize`. Internal caches include `m_files`, `m_cu_data`, `m_inline_origins`, `m_unwind_data`, and a bump allocator for saved DWARF expressions.

## Control flow
The plugin only advertises abilities for `ObjectFileBreakpad`. Compile-unit data is lazily built from `FUNC` records, with each function treated as one compile unit. `ParseCompileUnitAtIndex` chooses the CU primary file from the first line record after the `FUNC` and any `INLINE` records. Function parsing creates an LLDB `Function` from the `FUNC` address and size. Line-table/support-file parsing walks records until line parsing fails, maps file numbers through `SupportFileMap`, emits terminal line entries for sequences, and caches the result.

Inline block parsing loads `INLINE_ORIGIN` records, then consumes nested `INLINE` records before line records. Symbol-context resolution finds a CU range containing an address, then optionally resolves line entry, function, and innermost inline block. Public symbol population reads `PUBLIC` records and deduplicates by address. Unwind parsing indexes `STACK CFI` and `STACK WIN` records, then builds `UnwindPlan` rows by parsing Breakpad postfix expressions and serializing them as DWARF expressions.

## Dependencies
This implementation depends on Breakpad object-file and record parsing (`ObjectFileBreakpad`, `BreakpadRecords`), LLDB module/section/symbol/compile-unit/function/line-table/unwind APIs, `postfix::ParseOneExpression`, `postfix::ParseFPOProgram`, `postfix::ResolveSymbols`, and LLVM container/string utilities.

## Integration points
The file bridges `ObjectFileBreakpad` sections to LLDB's `SymbolFileCommon` contract. It integrates with LLDB address lookup, function lookup, symtab population, line-table lookup, inline block construction, and architecture-specific register resolution for unwind plans.

## Risks
Breakpad lacks full compile-unit structure, so the one-function-per-CU model is a lossy approximation. Base-address lookup failures prevent CU, symbol, and unwind construction. Line iteration assumes section text remains valid while iterating. Register naming differences are handled for x86/MIPS versus ARM/AArch64, but unsupported architectures or unusual register names can drop unwind rules. Several APIs are stubbed or partial, including regex function lookup, types, variables, imports, macros, and type systems.

## Test/build signals
Strong tests would load Breakpad object files containing `FILE`, `FUNC`, `INLINE`, `INLINE_ORIGIN`, `PUBLIC`, `STACK CFI`, and `STACK WIN` records. Expected signals include nonzero abilities, correct CU/function counts, address and source lookup success, line-table terminal entries, inline block nesting, symtab additions without duplicate addresses, parameter stack size for Windows unwind records, and valid unwind plans for CFI/FPO data.
