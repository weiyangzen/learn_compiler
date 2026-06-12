# Research: sources/llvm-project/bolt/lib/Core/MCPlusBuilder.cpp

## Purpose

This file implements target-independent `MCPlusBuilder` utilities for comparing MC instructions/operands/expressions, classifying terminators, storing BOLT annotations on `MCInst`, querying register effects, initializing register alias/size maps, and replacing operands with symbol references.

## Important APIs and Data Structures

- `equals` overloads compare `MCInst`, `MCOperand`, `MCExpr`, and `MCSpecifierExpr` using a symbol comparison callback.
- `isTerminator` respects `-terminal-x86-hlt` and `-terminal-trap`.
- Annotation APIs manage tail calls, EH info, GNU args size, jump tables, conditional tail calls, offsets, labels, sizes, dynamic branches, return-address state, and generic annotations.
- Register APIs include `getClobberedRegs`, `getTouchedRegs`, `getWrittenRegs`, `getUsedRegs`, `getSrcRegs`, `hasDefOfPhysReg`, `hasUseOfPhysReg`, `getAliases`, `initAliases`, and `initSizeMap`.
- `setOperandToSymbolRef` installs target expression operands with optional addends and relocation type.
- Internal data includes `AliasMap`, `SmallerAliasMap`, `SizeMap`, `Info`, `Analysis`, and `RegInfo`.

## Control Flow

Instruction equality checks opcode and prime operands, recursing through expression trees. Annotation setters encode metadata as immediate annotation operands and getters decode those operands by `MCAnnotation` index or named generic annotation. Removal scans from the last operand down to the first annotation operand and erases the matching annotation. `stripAnnotations` can preserve tail-call state while removing other annotations.

Register queries skip prefixes and CFI pseudo-instructions, then combine implicit defs/uses from `MCInstrDesc` with explicit def/use operands and register alias bitvectors. `getSrcRegs` treats calls as using all non-callee-saved registers, returns as using default live-outs, and REP instructions through target-specific REP register hooks. Initialization builds full alias maps from LLVM register alias/subregister iterators and size maps from register classes.

## Dependencies

The implementation depends on `MCPlusBuilder.h`, `MCPlus`, command-line options, LLVM MC instruction metadata, `MCInstrAnalysis`, `MCRegisterInfo`, `MCContext`, and BOLT command-line category definitions.

## Integration Points

Many Core files consume annotations managed here: `Exceptions.cpp` stores EH and GNU args-size data, `JumpTable.cpp` and `DynoStats.cpp` read jump-table/conditional-tail-call annotations, and layout/emission code uses instruction labels, offsets, and sizes. Register effect APIs are shared by analyses and transformations that need target-independent liveness or clobber information. Target-specific subclasses provide hooks such as branch classification, target expressions, REP registers, and default live-outs.

## Risks

Some expression forms are intentionally unsupported: target `MCExpr` equality and `MCSpecifierExpr` equality hit `llvm_unreachable` unless overridden. Pointer-valued annotations are stored through integer casts, so lifetime and pointer-size assumptions matter. `removeAnnotation` uses an unsigned decrement loop from the last operand to the first annotation operand and depends on annotation operands being suffix operands. Register alias accuracy depends on LLVM target register metadata and on target-specific hooks for calls, returns, and special instructions.

## Test and Build Signals

Tests should cover equality for constants, symbols, unary/binary/specifier expressions, all public annotation setters/getters/removers, preserving tail calls during strip, EH invoke update paths, jump-table annotation with index register, dynamic branch ids, register use/def alias expansion, and symbol-ref operand creation with and without addends. Target-specific tests should verify overrides for expressions and special instruction classes.
