# Research: sources/llvm-project/bolt/lib/Target/X86/X86MCSymbolizer.cpp

## Purpose

`X86MCSymbolizer.cpp` converts X86 immediate operands discovered during disassembly into symbolic `MCExpr` operands that BOLT can preserve, rewrite, and re-emit. It handles ordinary relocations, PC-relative memory displacements, linker-relaxable GOTPCRELX forms, and the X86-specific `R_X86_GOTPC64` corner case.

## Important APIs and Data Structures

- `X86MCSymbolizer::~X86MCSymbolizer()` supplies the out-of-line destructor for the target symbolizer.
- `tryAddingSymbolicOperand()` is the main hook called by LLVM MC disassembly when an immediate operand may be symbolizable.
- `handleGOTPC64()` returns `_GLOBAL_OFFSET_TABLE_` plus an adjusted addend for `R_X86_GOTPC64`.
- The implementation uses `BinaryFunction`, `BinaryContext`, `Relocation`, `BinaryData`, `MCInst`, `MCSymbolRefExpr`, `MCBinaryExpr`, and `MCConstantExpr`.
- The local `addOperand` lambda appends a symbol expression, optionally with an addend, to the instruction.
- The local `processPCRelOperandNoRel` lambda recognizes RIP-relative memory displacements even when no explicit relocation is available.

## Control Flow

`tryAddingSymbolicOperand()` first rejects branches, calls, implicit operands, and already-classified branch/call instructions. For real immediates, it prepares an expression-building helper and then attempts to identify PC-relative compound memory operands by checking the memory operand number, base register, scale, index, and displacement position.

The function checks for GOTPCRELX relocations across the whole instruction because the linker may rewrite the instruction rather than just the immediate field. If the operand is still PC-relative, it is symbolized from the decoded absolute value; if the linker converted it to an absolute address, BOLT looks up or creates `BinaryData` for that destination and uses its symbol directly.

For normal relocations, the symbolizer looks at the operand relocation offset, falls back to `getRelocationAt()`, and if no relocation exists tries PC-relative no-relocation symbolization. `R_X86_GOTPC64` takes a special path through `handleGOTPC64()`. Other relocations compute the referenced symbol value, notify `BinaryContext::handleAddressRef()` when symbol creation is enabled, adjust PC-relative addends from relocation placement to instruction end, and append the relocation symbol plus addend as an expression operand.

## Dependencies

The file depends on X86 relocation predicates in `Relocation`, X86 memory operand constants from `X86BaseInfo`, BOLT's `BinaryContext`/`BinaryFunction`/`MCPlusBuilder` model, LLVM MC expression classes, and the target register info used to identify the program counter register.

## Integration Points

This symbolizer is created by `X86MCPlusBuilder::createTargetSymbolizer()` during BOLT disassembly of X86 functions. Its symbolic operands become the relocation-aware representation used by later CFG construction, jump-table analysis, binary rewriting, and re-emission. It also feeds address-reference discovery through `BinaryContext::handleAddressRef()`.

## Risks

Incorrect relocation-offset matching can attach a symbol to the wrong operand. GOTPCRELX handling is deliberately broad over the instruction range because linker relaxation rewrites instructions; changing that logic can break relaxed binaries. `CreateNewSymbols=false` mode requires preexisting `BinaryData`; otherwise valid references may be left unsymbolized. `R_X86_GOTPC64` depends on detecting a valid GOT symbol and logs a non-fatal BOLT error if that symbol is absent.

## Test and Build Signals

Build coverage comes from compiling the X86 BOLT target. Functional signals include disassembly/rewrite tests for RIP-relative loads, no-relocation PC-relative references, GOTPCRELX relaxations, absolute GOTPCRELX destinations, and `R_X86_GOTPC64`. A strong runtime signal is that rewritten binaries retain correct GOT references and produce relocations accepted by the assembler/linker path.
