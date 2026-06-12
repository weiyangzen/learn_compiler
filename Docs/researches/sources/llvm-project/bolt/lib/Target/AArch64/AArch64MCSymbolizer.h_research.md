# Research: sources/llvm-project/bolt/lib/Target/AArch64/AArch64MCSymbolizer.h

## Purpose
This header declares the AArch64-specific `MCSymbolizer` used by BOLT during disassembly. Its job is to convert decoded immediate operands and relocation information into symbolic `MCExpr` operands while respecting AArch64 linker relaxation behavior.

## Important APIs/Data Structures
`AArch64MCSymbolizer` derives from LLVM `MCSymbolizer`. It stores a reference to the owning `BinaryFunction` and a `CreateNewSymbols` policy flag. The protected `adjustRelocation(const Relocation &, const MCInst &)` hook rewrites or suppresses relocations before symbolization. `isPageAddressValidForGOT()` checks whether a page address belongs to `.got`. The public override `tryAddingSymbolicOperand()` performs the actual operand insertion, and `tryAddingPcLoadReferenceComment()` is present for the base symbolizer interface.

Key data structures are `BinaryFunction`, `BinaryContext`, `Relocation`, `MCInst`, `MCSymbol`, and `MCExpr`.

## Control Flow
Construction initializes the base `MCSymbolizer` from the function's `MCContext`, stores the function reference, and records whether new symbols may be created. During disassembly, LLVM calls `tryAddingSymbolicOperand()` when it sees an immediate candidate. The implementation in the `.cpp` first consults relocations, then falls back to PC-relative address handling when allowed by `MCPlusBuilder`. `adjustRelocation()` and `isPageAddressValidForGOT()` are internal helpers used to decide whether a relocation should be used directly, transformed, redirected to a synthetic GOT symbol, or ignored.

## Dependencies
The header depends on `bolt/Core/BinaryFunction.h` for access to the owning function and binary context, `llvm/MC/MCDisassembler/MCSymbolizer.h` for the base interface, and `<optional>` for relocation adjustment results.

## Integration Points
`AArch64MCPlusBuilder::createTargetSymbolizer()` instantiates this class. The symbolizer uses `BinaryFunction` relocation lookup and `BinaryContext` symbol/address services, while the builder consumes the resulting symbolic operands for branch analysis, relaxation repair, relocation emission, and binary rewriting.

## Risks
The class stores a non-owning reference to `BinaryFunction`, so lifetime must exceed the symbolizer. The `CreateNewSymbols` flag changes behavior: disabling it can make unknown addresses unsymbolized. Incorrect relocation adjustment can produce wrong symbolic operands, especially around GOT, TLS, ADRP/ADD, and linker-relaxed sequences.

## Test/Build Signals
Compilation validates interface conformance with LLVM `MCSymbolizer`. Runtime/disassembly tests should cover AArch64 functions with relocations, PC-relative literals, GOT references, TLS relaxations, and symbolizer operation with and without new symbol creation. Build failures in this header usually indicate changes in `MCSymbolizer` or BOLT relocation APIs.
