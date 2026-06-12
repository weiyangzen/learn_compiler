# Research: sources/llvm-project/bolt/lib/Target/X86/X86MCSymbolizer.h

## Purpose

`X86MCSymbolizer.h` declares BOLT's X86 implementation of LLVM's `MCSymbolizer`. It defines the interface used during X86 disassembly to convert decoded immediate values into symbolic operands tied to BOLT `BinaryFunction` and relocation state.

## Important APIs and Data Structures

- `class X86MCSymbolizer : public MCSymbolizer` is the target-specific symbolizer.
- `BinaryFunction &Function` anchors symbolization to the function being disassembled and gives access to `BinaryContext`.
- `bool CreateNewSymbols` controls whether unknown address references may create new binary symbols or must resolve to existing `BinaryData`.
- `handleGOTPC64()` is the protected helper for `_GLOBAL_OFFSET_TABLE_` relocation handling.
- `tryAddingSymbolicOperand()` overrides LLVM MC's symbolic operand hook.
- `tryAddingPcLoadReferenceComment()` is overridden but implemented as a no-op in the `.cpp` file.

## Control Flow

The constructor initializes the base `MCSymbolizer` with the `MCContext` owned by the function's `BinaryContext`, stores the function reference, and records symbol-creation policy. Copy construction and assignment are deleted because the symbolizer owns function-specific state and is not meant to be reused across functions. Runtime control flows through LLVM MC disassembly into `tryAddingSymbolicOperand()`, with `handleGOTPC64()` used only for the X86 GOTPC64 relocation case.

## Dependencies

The header depends on BOLT's `BinaryFunction` and LLVM's `MCSymbolizer`. It references BOLT `Relocation`, LLVM `MCSymbol`, `Expected`, `MCInst`, and `raw_ostream` through included or transitively available declarations.

## Integration Points

`X86MCPlusBuilder.cpp` constructs this class for X86 functions. The implementation collaborates with `BinaryContext`, `BinaryData`, `Relocation`, and `MCPlusBuilder` to attach symbolic operands that later BOLT passes consume for branch targets, data references, relocations, and emitted assembly.

## Risks

The lifetime of `Function` and its `BinaryContext` must exceed the symbolizer lifetime. The `CreateNewSymbols` flag changes behavior substantially, so callers must choose the mode that matches whether BOLT is allowed to discover new address references. Because the class is part of the MC disassembly path, signature drift with LLVM `MCSymbolizer` overrides will break compilation.

## Test and Build Signals

Build signals include successful compilation against the current LLVM MC disassembler interfaces. Behavioral signals come from X86 disassembly tests that verify symbolic operands are attached under both symbol-creating and non-symbol-creating modes, especially for GOT and PC-relative references.
