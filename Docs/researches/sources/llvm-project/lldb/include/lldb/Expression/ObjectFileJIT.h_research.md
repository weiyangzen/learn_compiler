# Research: sources/llvm-project/lldb/include/lldb/Expression/ObjectFileJIT.h

## Purpose
Defines a synthetic `ObjectFile` implementation for JIT-generated code so LLDB can present generated sections and symbols through normal module/object-file APIs.

## Important APIs/Data Structures
`ObjectFileJITDelegate` supplies byte order, address size, symtab, sections, and architecture. `ObjectFileJIT` overrides object-file parsing, section/symbol creation, UUID, dependent modules, entry/base address, type, and strata.

## Control Flow
A JIT owner implements the delegate. `ObjectFileJIT` is initialized as an object-file plugin, delegates architecture and layout queries back to the JIT owner, and makes generated code visible as an executable object file.

## Dependencies
Uses `Address`, `Section`, `ObjectFile`, `Symtab`, and `ArchSpec`.

## Integration Points
Consumes data from `IRExecutionUnit` through `ObjectFileJITDelegate` and feeds LLDB module, section, symbol, and disassembly workflows.

## Risks
The synthetic object file has no conventional on-disk header, so parse/type/UUID behavior must stay consistent with consumers that expect real object files. Delegate lifetime and section address accuracy are critical.

## Test/Build Signals
Build tests should include object-file plugin registration. Runtime tests should inspect JIT module sections/symbols and verify architecture, address size, executable type, and disassembly visibility.
