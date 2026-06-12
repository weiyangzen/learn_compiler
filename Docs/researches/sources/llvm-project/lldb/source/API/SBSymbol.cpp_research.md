# Research: sources/llvm-project/lldb/source/API/SBSymbol.cpp

## Purpose

`SBSymbol.cpp` implements the public `lldb::SBSymbol` wrapper around `lldb_private::Symbol`. It exposes symbol identity, names, addresses, size, classification, and disassembly entry points to LLDB's stable SB API.

## Important APIs and Data Structures

- `SBSymbol` stores a non-owning `lldb_private::Symbol *` in `m_opaque_ptr`.
- Name APIs return `GetName()`, `GetDisplayName()`, `GetMangledName()`, and `GetBaseName()` through `ConstString`/`Mangled` storage.
- Address APIs expose `GetStartAddress()`, `GetEndAddress()`, `GetValue()`, `GetSize()`, and `GetPrologueByteSize()`.
- Metadata APIs include `GetID()`, `IsExternal()`, `IsSynthetic()`, `IsDebug()`, `GetTypeAsString()`, and `GetTypeFromString()`.
- `GetInstructions()` builds `SBInstructionList` values using a target and optional flavor string.

## Control Flow

Most methods instrument the API call, check `m_opaque_ptr`, and either forward directly to `Symbol` or return a neutral value such as `nullptr`, `0`, `false`, or an empty SB object. Disassembly resolves the symbol's address range, obtains the target execution context, and delegates to LLDB's disassembler support. Description output asks the underlying symbol to dump itself when present.

## Dependencies

The file depends on `SBSymbol`, `SBStream`, `SBInstructionList`, `SBTarget`, `SBAddress`, `Disassembler`, `Module`, `Symbol`, `ExecutionContext`, `Target`, and API instrumentation. It also relies on `SymbolType` string conversion helpers provided by the private symbol layer.

## Integration Points

`SBSymbol` is returned by symbol context, module, target, and frame lookup APIs. It bridges debugger clients to private symbol-table entries without transferring ownership. Its disassembly path integrates symbol metadata with target architecture and execution-context state.

## Risks

The wrapper holds a raw pointer, so lifetime is controlled by the owning module or symbol table; stale symbols are possible if callers outlive that owner. Address and instruction APIs depend on valid target/module context. Name getters return stable C strings from LLDB string pools, but null symbols intentionally collapse to empty results rather than errors.

## Test/Build Signals

Build coverage should catch mismatches with `Symbol`, `SBAddress`, and disassembler interfaces. Runtime signals include valid names for mangled/demangled symbols, correct start/end addresses, robust null-symbol behavior, and successful instruction lists for symbols in targets with supported architectures.
