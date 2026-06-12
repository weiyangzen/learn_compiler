# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFASTParser.h

## Purpose
Declares the abstract interface for DWARF-to-AST parsers and shared DWARF parsing helpers. It allows `SymbolFileDWARF` to delegate language/type-system-specific AST construction to a concrete parser.

## Important APIs/data structures
`DWARFASTParser` stores a `Kind` enum currently containing `DWARFASTParserClang`. Pure virtual methods cover type parsing, demangled-name construction, function parsing, type completion, declaration lookup, declaration-context lookup, parsing all DIEs in a declaration context, and class template parameter extraction. Shared helpers include static `ParseChildArrayInfo`, instance `GetTypeForDIE`, static `GetAccessTypeFromDWARF`, and `GetKind`.

## Control flow
Concrete subclasses implement the virtual methods for an AST backend. Callers can use `GetKind` for parser identification and the shared helper methods for recurring DWARF patterns that do not require backend-specific AST mutation.

## Dependencies
The header depends on `DWARFDefines.h`, LLDB `PluginInterface`, `SymbolFile`, `CompilerDecl`, `CompilerDeclContext`, enumerations, and `<optional>`. It forward-declares `CompileUnit`, `ExecutionContext`, `DWARFDIE`, and `SymbolFileDWARF`.

## Integration points
This class is a central interface between DWARF symbol parsing and the Clang type system implementation. It is used by DWARF code that needs to parse types/functions/declarations without hard-coding all parser behavior in `SymbolFileDWARF`.

## Risks
Adding a new AST parser kind requires extending the enum and providing a full implementation of all virtual methods. Because the interface is broad, changes can ripple through Clang parser code and symbol-file behavior. Shared helper semantics must remain compatible with all parser backends.

## Test/build signals
Compilation verifies that concrete parsers implement the complete interface. Behavioral tests should exercise calls through the abstract interface, especially type parsing/completion and declaration-context operations, plus the shared helpers implemented in the `.cpp`.
