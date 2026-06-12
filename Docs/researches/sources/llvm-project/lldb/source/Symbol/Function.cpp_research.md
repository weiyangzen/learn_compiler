# Research: sources/llvm-project/lldb/source/Symbol/Function.cpp

## Purpose
`Function.cpp` implements LLDB symbol-layer objects for functions, inline functions, and call edges. It stores function identity, names, declarations, address ranges, blocks, type links, source info, disassembly access, call-site graph data, and prologue-size estimation.

## Important APIs/data structures
- `FunctionInfo` stores a function name and declaration location, with dumping, comparison, and memory-size helpers.
- `InlineFunctionInfo` extends `FunctionInfo` with mangled names and call-site declarations.
- `CallEdge`, `DirectCallEdge`, and `IndirectCallEdge` represent direct or expression-computed call graph edges, including caller address, tail-call flag, and call-site parameters.
- `Function` stores compile unit, type uid/type pointer, `Mangled` name, root `Block`, entry address, ranges, prologue size, call-edge cache, and flags.
- Key APIs include `GetBlock()`, `GetType()`, `GetCompilerType()`, `GetSourceInfo()`, `GetCallEdges()`, `GetCallEdgeForReturnAddress()`, `GetInstructions()`, `GetDisassembly()`, `GetPrologueByteSize()`, `GetDeclContext()`, and `GetCompilerContext()`.

## Control flow
Function construction converts absolute ranges into block-relative ranges and finalizes them. Source lookup first tries the function type declaration, then the compile unit line table. `GetSourceInfo()` walks line-table entries over all ranges and computes a source-line span for the primary source file. Call edges are parsed once under a mutex from the owning block's `SymbolFile`, sorted, and later searched by return PC. Direct call edges lazily resolve a symbol name through a `ModuleList`; indirect edges evaluate a DWARF expression in the current execution context, fix code addresses through the process, resolve the load address, and find the callee function. `GetBlock()` lazily parses recursive block info. `GetType()` lazily resolves `m_type_uid`. `GetPrologueByteSize()` uses early line-table entries, prologue-end flags, first line changes, and line-zero entries to estimate the prologue extent.

## Dependencies
The file depends on `CompileUnit`, `Block`, `Type`, `CompilerType`, `LineTable`, `SymbolFile`, `Module`, `ModuleList`, `Disassembler`, `Target`, `ExecutionContext`, `Language`, `DWARFExpressionList`, `Value`, `AddressRange`, `Mangled`, `Declaration`, LLDB logging, and LLVM helpers.

## Integration points
`Function` is a core `SymbolContext` participant and ties compile-unit debug info to runtime addresses. It feeds stepping, source display, disassembly, breakpoint resolution, inline-call reporting, call graph/tail-call handling, language plugins, type lookup, and prologue skipping. `CompileUnit` owns functions by uid, and line tables and blocks supply source and lexical structure.

## Risks
Lazy parsing means missing or unavailable `SymbolFile` state can leave blocks, types, or call edges unresolved. Direct call-edge resolution picks the first matching symbol, which may be ambiguous. Indirect call-edge resolution depends on valid execution context, register context, process code-address fixing, and target load-address resolution. Prologue-size estimation is heuristic and only scans a small number of line entries. Source range computation ignores inlined functions and included files by matching support-file identity. `GetBlock()` marks block info parsed even after reporting a missing module.

## Test/build signals
Tests should cover function construction with multiple ranges, lazy block/type parsing, source info from declarations and line tables, disassembly range requests, direct and indirect call-edge resolution, tail-call filtering, return-PC lookup ordering, prologue-end and line-zero heuristics, language guessing, declaration context retrieval, and optimized-state inheritance from the compile unit.
