# Research: sources/llvm-project/lldb/source/Symbol/PostfixExpression.cpp

## Purpose
`PostfixExpression.cpp` parses simple postfix expressions used by symbol-file formats and emits equivalent DWARF expression opcodes. It also provides a visitor-based symbol resolution pass so parsed symbolic operands can be replaced before code generation.

## Important APIs/Data Structures
- `postfix::ParseOneExpression` parses one whitespace-tokenized postfix expression into a `Node` tree allocated from `llvm::BumpPtrAllocator`.
- `postfix::ParseFPOProgram` parses frame-pointer-omission style assignment programs split by `=`, producing `(lhs, rhs-node)` pairs.
- `SymbolResolver` is a `Visitor<bool>` that recursively replaces `SymbolNode` instances via a caller callback.
- `DWARFCodegen` is a `Visitor<>` that emits DWARF bytes into `Stream`.
- Supported operators are binary `+`, `-`, `@` for alignment, and unary `^` for dereference.

## Control Flow
Parsing uses a stack. Binary operators pop right and left operands, unary operators pop one operand, integer tokens create `IntegerNode`, and all other tokens become `SymbolNode`. The parse succeeds only if the stack ends with exactly one node. FPO program parsing expects a trailing empty expression after splitting on `=`, then treats each segment as a left-hand token plus a postfix right-hand expression.

Symbol resolution walks the tree depth-first. If the replacer returns a different node for a symbol, resolution dispatches into the replacement, allowing nested symbols to be resolved. DWARF generation recursively emits operands, then operator opcodes. `InitialValueNode` uses `DW_OP_pick` based on tracked stack depth; register nodes use `DW_OP_breg0..31` or `DW_OP_bregx`.

## Dependencies
The file depends on `PostfixExpression.h` node/visitor definitions, `lldb/Core/dwarf.h` DWARF opcode constants, `Stream` byte/LEB writers, and LLVM string helpers including token parsing and integer conversion.

## Integration Points
Callers provide symbol replacement policy through `ResolveSymbols`, then invoke `ToDWARF` to serialize into LLDB's stream abstraction. Register and initial-value nodes integrate with unwind or symbol-file consumers that need DWARF-compatible expressions.

## Risks
- The parser is intentionally small and rejects malformed stack shapes; callers must handle `nullptr` or empty results.
- The align operator assumes the right operand is a power of two and emits `a & ~(b - 1)` without validation.
- `DWARFCodegen::Visit(SymbolNode)` is unreachable; all symbols must be resolved first.
- Stack-depth tracking assumes an initial value is already on the DWARF evaluation stack.

## Test/Build Signals
Useful tests include malformed postfix expressions, FPO programs with missing trailing assignment, symbol replacement chains, register numbers above and below 31, `InitialValueNode` emission, and byte-level DWARF output for `+`, `-`, `@`, and `^`. Build signals include visitor interface changes or DWARF opcode constant movement.
