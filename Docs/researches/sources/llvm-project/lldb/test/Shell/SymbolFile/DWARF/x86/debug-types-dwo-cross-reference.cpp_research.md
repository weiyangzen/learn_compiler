# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/debug-types-dwo-cross-reference.cpp

## Purpose
This C++ split-DWARF test verifies that LLDB can resolve cross-references between debug type units stored in separate `.dwo` files. It models one object containing `A` and another containing `B` with references back to `A`.

## Important APIs/Data Structures
The important structures are clang-generated `.dwo` files, `.debug_types` type units from `-fdebug-types-section`, split compile units from `-gsplit-dwarf`, and variables `a`, `b`, and `**b.a`. `llvm-dwarfdump` checks that each DWO has one relevant unit shape before LLDB runs.

## Control Flow
Two object files are compiled from the same source with `-DONE` and `-DTWO`. Each `.dwo` is dumped for structural validation, then `ld.lld` links the skeleton objects. LLDB evaluates `target var a b **b.a`, forcing type and value resolution across DWO boundaries.

## Dependencies
Requires `lld`. Depends on clang split-DWARF output, `llvm-dwarfdump`, lld, LLDB, and FileCheck.

## Integration Points
This integrates DWO discovery, type-unit signature lookup, cross-CU type references, and value printing through pointers.

## Risks
Risks include LLDB loading only the current DWO, failing to find a foreign type signature, or constructing incomplete types for nested pointer dereferences.

## Test and Build Signals
Passing signals are `(const A) a = (a = 42)`, a valid `B` value with pointer field `a`, and `(const A) **b.a = (a = 42)`.
