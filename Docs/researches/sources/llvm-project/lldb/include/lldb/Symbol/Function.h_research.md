# Research: sources/llvm-project/lldb/include/lldb/Symbol/Function.h

## Purpose
Declares LLDB function metadata, inline-function metadata, call-edge modeling, and the `Function` symbol-context scope.

## Important APIs/Data Structures
`FunctionInfo` stores declaration/name metadata. `InlineFunctionInfo` adds mangled/display name and call-site declaration. `CallSiteParameter`, `CallEdge`, `DirectCallEdge`, and `IndirectCallEdge` model call graph edges and call-site parameters. `Function` derives from `UserID` and `SymbolContextScope`, stores compile unit, UID, type UID, mangled name, address, block tree, frame-base expression, prologue size, call edges, source info cache, and mutexes. APIs cover symbol-context calculation, ranges, language/source info, call-edge lookup, block access, compile-unit access, descriptions, frame-base expression, names, memory size, prologue, and call-edge parsing.

## Control Flow
Symbol-file plugins create `Function` objects and populate ranges, block trees, and debug expressions. Query paths calculate symbol contexts, retrieve source ranges, find call edges by return address, and expose blocks/variables for stack and source views. Call-edge resolution may search module lists or evaluate DWARF expressions.

## Dependencies
Depends on address ranges, declarations, mangled names, DWARF expression lists, blocks, user ids, LLDB forwards, LLVM `ArrayRef`, and mutex support.

## Integration Points
Integrated by compile units, symbol contexts, breakpoint resolution, stack frames, inline call stacks, variable lookup, and unwind/source display.

## Risks
Function and block range consistency is fundamental. Lazy call-edge parsing and cached source info need locking. Direct versus indirect call resolution can be expensive or context-sensitive. Inline metadata affects user-visible stack traces and stop contexts.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
