# Research: sources/llvm-project/lldb/include/lldb/Symbol/PostfixExpression.h

## Purpose
`PostfixExpression.h` declares support for parsing postfix expressions from symbol formats and converting them to DWARF expressions. This is used for compact unwind or frame-pointer-omission style rules that need expression rewriting.

## Important APIs and Data Structures
The `lldb_private::postfix` namespace defines a vtable-free AST rooted at `Node`, with concrete nodes for binary operations (`Align`, `Minus`, `Plus`), unary dereference, initial value, integer literals, register references, and unresolved symbols. `Visitor<ResultT>` dispatches by `Node::Kind` and passes `Node *&` so visitors can replace nodes in place. `ResolveSymbols` rewrites `SymbolNode`s through a callback. `MakeNode` allocates trivially destructible nodes from a `BumpPtrAllocator`.

Parsing and serialization APIs are `ParseOneExpression`, `ParseFPOProgram`, and `ToDWARF`.

## Control Flow
Callers allocate AST nodes in a bump allocator, parse one expression or a program of named expressions, optionally resolve symbolic nodes into concrete register or expression nodes, then serialize the symbol-free AST into DWARF bytecode. Visitor dispatch uses a manual switch and LLVM casts rather than virtual methods.

## Dependencies
The header depends on LLVM `StringRef`, `BumpPtrAllocator`, casting utilities, and `std::vector`. It forward-declares `Stream` for DWARF serialization output.

## Integration Points
This module integrates with symbol-file formats that encode unwind/register calculations in postfix form and with DWARF consumers through `ToDWARF`. Register symbol resolution connects parser output with architecture-specific register numbering supplied elsewhere.

## Risks
AST nodes store `StringRef` and raw child pointers, so input string and allocator lifetimes must outlive all expression processing. `MakeNode` requires trivial destructibility because destructors are never run. `ToDWARF` requires no unresolved `SymbolNode`s; callers must enforce `ResolveSymbols` success before serialization. In-place visitor replacement can create cycles or dangling references if replacers return nodes with incompatible lifetimes.

## Test/Build Signals
Tests should parse integer, register, initial-value, unary, binary, alignment, and FPO-program expressions; validate symbol replacement recursion and failure paths; and compare generated DWARF bytes against expected encodings. Build signals include successful use with LLVM RTTI casts and allocator constraints.
